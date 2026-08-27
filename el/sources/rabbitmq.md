# 🐇 RabbitMQ / MQTT Source

!!! info "Available from el-fmk 1.0.1"
    The `rabbitmq` source was introduced in **el-fmk 1.0.1**.

The `rabbitmq` source connector allows you to consume messages from an MQTT broker (including RabbitMQ with the MQTT plugin enabled). It connects via the **MQTT protocol** using [paho-mqtt](https://pypi.org/project/paho-mqtt/) and collects messages from one or more topics for a configurable duration.

---

## 🔐 Credentials

Define your connection to the MQTT broker under the `rabbitmq.credentials` section:

| Field       | Type    | Required | Description                                                                |
|-------------|---------|----------|----------------------------------------------------------------------------|
| `host`      | string  | ✅       | Broker hostname, e.g. `rqabe.preprod.inetpsa.com`                         |
| `port`      | integer | ❌       | MQTT port. Default: `1883` (plain), use `8883` or `8084` for TLS           |
| `username`  | string  | ✅       | MQTT username                                                              |
| `password`  | string  | ✅       | MQTT password — store as a secret                                          |
| `use_tls`   | boolean | ❌       | Enable **server-side one-way TLS** — the client verifies the broker certificate against the OS/corporate trust store (no client cert). Auto-set to `true` when `port` is `8883` or `8084` |

---

## 📄 `resource_name`: `mqtt_topic`

Each entry in the `mqtt_topic` list defines one MQTT topic to subscribe to, collected into a single destination table.

### 📋 Topic Config Parameters

| Attribute          | Type    | Required | Default | Description                                                     |
|--------------------|---------|----------|---------|-----------------------------------------------------------------|
| `table_name`       | string  | ✅       |         | Destination table name                                          |
| `topic`            | string  | ✅       |         | MQTT topic to subscribe to, e.g. `psa/DLT/events/FirstTest`    |
| `timeout_sec`      | integer | ✅       |         | How long to wait for messages (seconds) before disconnecting    |
| `max_messages`     | integer | ✅       |         | Max messages a run collects. Under `at_least_once` each is acked **only after the load completes** and this must be **≤ the broker's MQTT consumer prefetch** (RabbitMQ default `10`); under `at_most_once` the prefetch no longer caps throughput |
| `client_id`        | string  | ✅       |         | Stable MQTT client identifier the broker uses to resume a persistent session |
| `clean_session`    | boolean | ✅       |         | `false` = broker keeps the session/subscriptions for this `client_id` across reconnects; `true` = start fresh each connection |
| `qos`              | integer | ❌       | `1`     | MQTT Quality of Service level: `0`, `1`, or `2`. **At-least-once delivery requires `qos ≥ 1`** (QoS `0` cannot be acknowledged or redelivered) |
| `delivery`         | string  | ❌       | `at_least_once` | When messages are acked: `at_least_once` holds them unacked until the load succeeds (safe — failed load redelivers — but throughput is capped at the broker prefetch); `at_most_once` acks on receipt during extraction (lifts the cap, but a load failure **after** the ack loses those messages). Use `at_most_once` only for loss-tolerant streams |
| `content_type`     | string  | ❌       | `json`  | `json` — parse payload as JSON object; `text` — store raw string in `message` column |
| `log_interval_sec` | integer | ❌       | `30`    | How often (seconds) to log progress while waiting for messages  |
| `is_incremental`   | boolean | ❌       | `true`  | Used by dbt_gen to set `copyinto_mode: concat` (this source always appends) |

!!! warning "`max_messages` and broker prefetch (`at_least_once`)"
    Under the default `at_least_once` mode, messages are held **unacknowledged** on the broker until dlt finishes loading them, and an MQTT broker only delivers up to its **consumer prefetch** (RabbitMQ default `10`) unacked messages at a time. Keep `max_messages` **≤ that prefetch**, otherwise a run simply tops out at the prefetch and waits for `timeout_sec`. To process more per run, either raise the broker's `mqtt.prefetch` and lift `max_messages` to match, or switch to `at_most_once` (below).

!!! info "Delivery semantics — choosing `delivery`"
    This source does not support incremental extraction. Each run collects up to `max_messages` messages (or until `timeout_sec`) and loads them with `append` write disposition. The `delivery` mode controls **when** each message is acknowledged:

    - **`at_least_once`** (default): messages are acked **only after the load succeeds**. A failed load leaves them for redelivery on the next run (no data loss); a load that succeeds but dies before acknowledging may redeliver, producing **duplicates** (the accepted trade-off). Throughput per run is capped at the broker prefetch.
    - **`at_most_once`**: each message is acked **on receipt during extraction**, which frees its prefetch slot immediately so a single run can drain far more than the prefetch. The trade-off is that a load failure **after** the ack **loses** those messages. Use only for loss-tolerant streams (e.g. high-rate telemetry).

---

## 📦 Example Configuration

```yaml title="el/rabbitmq.yml"
auto_compile_prod_from_stage_target: false

stage:
  sources:
    rabbitmq:
      credentials:
        host: "{{EL-MFG-STG--MQTT-HOST}}"
        port: 1883
        use_tls: false   # set true (and use port 8883/8084) for server-side one-way TLS
        username: "{{EL-MFG-STG--MQTT-USERNAME}}"
        password: "{{EL-MFG-STG--MQTT-PASSWORD}}"
      mqtt_topic:
        - table_name: first_test_events
          topic: psa/DLT/events/FirstTest
          qos: 1
          timeout_sec: 60
          max_messages: 10          # ≤ broker MQTT prefetch (RabbitMQ default 10)
          content_type: json
          client_id: el-fmk-first-test-events
          clean_session: false

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: ci
      business_domain_code: ict
      schema_contract: add_new_column
```

---

## 🔌 How It Works

1. The framework connects to the MQTT broker and subscribes to each configured topic with **manual acknowledgement** enabled.
2. Messages are collected for up to `timeout_sec` seconds (or until `max_messages` is reached, whichever comes first).
3. Progress is logged every `log_interval_sec` seconds during the wait.
4. All collected messages are yielded as dlt records and loaded to the destination.
5. Acknowledgement depends on `delivery`:
    - **`at_least_once`** (default): messages are **held unacknowledged** on the live session during steps 2–4, then acked (PUBACK) and the connection closed **only after the load succeeds**. A failed load skips this step, so the messages remain on the broker for redelivery.
    - **`at_most_once`**: each message is acked (PUBACK) **as it arrives** in step 2, then the session is closed once collection ends. A load failure after that point loses the messages.

---

## 🔒 TLS

The source supports **server-side one-way TLS**: the client verifies the broker's certificate against the OS/corporate trust store (no client certificate is sent). It is **automatically enabled** when `port` is set to `8883` or `8084`; for other ports, set `use_tls: true` explicitly if your broker requires it. If the broker's certificate is signed by an internal CA, that CA must be present in the runtime's trust store.

---

## 🧪 Multiple Topics

You can subscribe to multiple topics in a single EL task by adding more entries to `mqtt_topic`. Each topic maps to its own destination table:

```yaml
      mqtt_topic:
        - table_name: events_topic_a
          topic: psa/DLT/events/TopicA
          timeout_sec: 60
          max_messages: 10
          client_id: el-fmk-events-topic-a
          clean_session: false
        - table_name: events_topic_b
          topic: psa/DLT/events/TopicB
          timeout_sec: 30
          max_messages: 5
          client_id: el-fmk-events-topic-b
          clean_session: false
```

In Airflow, each topic is run as a separate task via `table_index`.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
