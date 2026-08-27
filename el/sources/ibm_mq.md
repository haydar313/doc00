# 📨 IBM MQ (MQ Series) Source

!!! info "Available from el-fmk 1.1.0"
    The `ibm_mq` source was introduced in **el-fmk 1.1.0**.

!!! warning "Requires the IBM MQ client libraries"
    This source consumes messages through the MQI using the [`ibmmq` (mq-mqi-python)](https://github.com/ibm-messaging/mq-mqi-python) binding, which links against IBM's **MQ client C libraries**. Those libraries must be available in the runtime at execution time (see the [library prerequisites](https://github.com/ibm-messaging/mq-mqi-python)). `ibmmq` is packaged as the optional **`ibm_mq`** extra so it is not pulled into the base install.

The `ibm_mq` source connector consumes messages from **IBM MQ (MQ Series)** point-to-point queues and loads them as destination tables. It is designed for asynchronous, near-real-time integration payloads (transactional messages, MES / shopfloor events, XML integration flows) exchanged between enterprise systems.

---

## 🔐 Credentials

Define your connection to the queue manager under the `ibm_mq.credentials` section. Every value is plain config except the **password**, which must be supplied via a `{{ }}` secret placeholder resolved from the platform secret store at runtime.

| Field                | Type    | Required | Default | Description                                                                 |
|----------------------|---------|----------|---------|-----------------------------------------------------------------------------|
| `host`               | string  | ✅       |         | Queue manager host                                                          |
| `channel`            | string  | ✅       | *none*  | Server-connection (SVRCONN) channel name, as defined by your MQ administrator — e.g. `DEV.APP.SVRCONN`, `SYSTEM.DEF.SVRCONN` or `root`. The framework has no default and never hard-codes a value |
| `queue_manager`      | string  | ✅       |         | Queue manager name, e.g. `QM1`                                              |
| `port`               | integer | ❌       | `1414`  | Queue manager listener port (MQI default `1414`)                            |
| `username`           | string  | ✅       |         | MQ username — see [connection identity](#connection-identity)               |
| `password`           | string  | ✅       |         | MQ password — store as a secret (`{{ }}` placeholder)                       |
| `ssl_cipher_spec`    | string  | ❌       |         | TLS CipherSpec matching the SVRCONN channel; setting it enables a TLS client connection (see [TLS](#tls)) |
| `ssl_key_repository` | string  | ❌       |         | Path stem of the client key database (`.kdb`) for TLS, **without** the suffix |
| `client_id`          | string  | ❌       |         | Optional connection identifier used for traceability (logged and stamped onto every record) |

### 🪪 Connection identity

`username` and `password` are **both required**. The MQI only sends an identity when an **MQCSP** structure is populated, and the binding fills it in only when a user is supplied — with either value missing, `AuthenticationType` stays `MQCSP_AUTH_NONE`, no identity is flowed, and the queue manager falls back to the **OS user running the task** (`root` in the el-fmk image). The connection still reports success, so this used to be invisible. The framework now rejects the config at `check` time and at connect time, and the connect log line names the user being authenticated:

```text
Connecting to IBM MQ | queue_manager=QM1 | channel=root | conn=mq-host(1414) | user=app_user | client_id=None
```

!!! warning "Still seeing `root` on the queue manager side?"
    Once credentials are flowed correctly, the remaining causes are **server-side**:

    - **`ADOPTCTX(NO)`** on the `CONNAUTH` `AUTHINFO` object — MQ validates the password but keeps using the asserted OS user id for authority checks. Ask your MQ administrator for `ALTER AUTHINFO(...) ADOPTCTX(YES)` followed by `REFRESH SECURITY TYPE(CONNAUTH)`.
    - A non-blank **`MCAUSER`** on the SVRCONN channel, which overrides the asserted identity.
    - A **CHLAUTH** rule mapping the client to a different user id.

---

## 📄 `resource_name`: `ibm_mq_queue`

Each entry in the `ibm_mq_queue` list defines one MQ queue to consume, collected into a single destination table.

### 📋 Queue Config Parameters

| Attribute              | Type    | Required | Default   | Description                                                                 |
|------------------------|---------|----------|-----------|-----------------------------------------------------------------------------|
| `table_name`           | string  | ✅       |           | Destination table name                                                      |
| `queue_name`           | string  | ✅       |           | Source MQ queue name, e.g. `DEV.QUEUE.1`                                     |
| `max_messages`         | integer | ✅       |           | Hard cap on how many messages one run collects (per-run batch size)         |
| `messaging_model_type` | string  | ❌       | `p2p`     | Messaging model. Only `p2p` (point-to-point queue consumption) is implemented; `pub_sub` raises at runtime |
| `message_format`       | string  | ❌       | `xml`     | Body decoding: `xml` = raw XML string (validated for well-formedness); `json` = parsed JSON object; `binary` = base64-encoded string of the raw bytes |
| `job_timeout_sec`      | integer | ❌       | `300`     | Wall-clock deadline for the whole collection loop, in seconds. A ceiling, not a dwell time — with `stop_when_empty` the run usually ends long before it. Keep it shorter than the DAG's schedule interval, or a run can outlive its own schedule and compete with the next one |
| `wait_interval_ms`     | integer | ❌       | `5000`    | `MQGMO` wait interval per `get()` call, in milliseconds. With `stop_when_empty` this doubles as the threshold for declaring the queue empty, so on a slow feed it must exceed the producer's gap between messages (see [Tuning the polling window](#tuning-the-polling-window)) |
| `stop_when_empty`      | boolean | ❌       | `true`    | Stop as soon as the queue looks drained instead of waiting out `job_timeout_sec`. "Drained" means one `get()` found nothing within `wait_interval_ms` — not that the queue is verified empty. Set `false` to keep polling until the deadline, which makes **every** run last the full `job_timeout_sec` and holds the MQ syncpoint open that whole time |
| `ack_mode`             | string  | ❌       | `manual`  | When a consumed message is removed from the queue (see [delivery semantics](#delivery-semantics)) |
| `encoding`             | string  | ❌       | `utf-8`   | Text codec used to decode `xml`/`json` message bodies                       |
| `max_message_length`   | integer | ❌       | `4194304` | Per-message `MQGET` buffer size, in bytes (default 4 MB)                     |
| `is_incremental`       | boolean | ❌       | `true`    | Used by dbt_gen to set `copyinto_mode: concat` (this source always appends) |

### 📬 Delivery semantics

!!! info "Delivery semantics — choosing `ack_mode`"
    IBM MQ is inherently incremental: messages are consumed sequentially and, once committed, are removed from the queue. This source does not use a cursor — each run drains up to `max_messages` messages (or until `job_timeout_sec`) and loads them with the `append` write disposition. The `ack_mode` controls **when** each message is removed:

    - **`manual`** (default): messages are `MQGET` under an **MQ syncpoint** (unit of work) that is committed **only after the load succeeds**. A failed load never commits, so the queue manager **backs the messages out** and redelivers them on the next run — **no data loss**. A load that succeeds but dies before committing may redeliver, producing **duplicates** (the accepted at-least-once trade-off).
    - **`auto`**: messages are `MQGET` **without** syncpoint, so the queue manager removes each one on get. A load failure after that point **loses** those messages. Use only for loss-tolerant streams.

### 🧾 Record columns

!!! note "Message payload columns"
    Every record carries connection metadata (`queue_manager`, `queue_name`, `channel`, `host`, `port`, `client_id`), message identifiers (`message_id`, `correlation_id`), an `extracted_at_utc` timestamp, the decoded `payload`, and a `parse_error` column. Malformed XML/JSON is **not dropped** — the raw body is kept in `payload` and the reason is recorded in `parse_error`, so the whole syncpoint batch commits atomically.

---

## 📦 Example Configuration

```yaml title="el/ibm_mq.yml"
auto_compile_prod_from_stage_target: false

stage:
  sources:
    ibm_mq:
      credentials:
        host: "{{EL-MFG-STG--IBM-MQ-HOST}}"
        port: 1414
        # Server-connection (SVRCONN) channel name. This is NOT fixed by the framework —
        # use whatever the MQ administrator defined on the queue manager. There is no
        # default and no hard-coded value: omitting it fails the config check.
        # Common examples: "DEV.APP.SVRCONN", "SYSTEM.DEF.SVRCONN", or "root".
        channel: "root"
        queue_manager: "QM1"
        username: "{{EL-MFG-STG--IBM-MQ-USERNAME}}"
        password: "{{EL-MFG-STG--IBM-MQ-PASSWORD}}"
      ibm_mq_queue:
        - table_name: first_test_events
          queue_name: DEV.QUEUE.1
          messaging_model_type: p2p
          message_format: xml
          max_messages: 100
          job_timeout_sec: 60
          wait_interval_ms: 5000
          ack_mode: manual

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

1. The framework connects to the queue manager over the configured server-connection channel and opens the target queue.
2. Before consuming, the queue is inspected once and its type, depth, reader count and get-inhibited flag are logged. An alias is resolved to the queue that actually holds the messages, because an alias has no depth of its own. This is best-effort: an account with `+get` but no `+inq` loses the diagnostics, never the messages.
3. Messages are `MQGET` in a loop, waiting up to `wait_interval_ms` per call, until `max_messages` is reached, the `job_timeout_sec` deadline passes, or (with `stop_when_empty: true`) one `get()` returns nothing within `wait_interval_ms`.
4. Each body is decoded according to `message_format` (`xml` / `json` / `binary`); parse errors are captured in the record rather than dropped.
5. All collected messages are yielded as dlt records and loaded to the destination.
6. Removal from the queue depends on `ack_mode`:
    - **`manual`** (default): messages are held under an **uncommitted syncpoint** during steps 3–5, then **committed only after the load succeeds**. A failed load skips the commit, so MQ backs the messages out and they remain on the queue for redelivery.
    - **`auto`**: each message is removed **on get** in step 3; a load failure after that point loses them.

---

## ⏱️ Tuning the polling window

`stop_when_empty` defaults to `true`, and "drained" means only that **one `get()` returned nothing within `wait_interval_ms`**. The MQI offers no verified-empty signal, so on a slow feed that is a coin toss rather than a drain — a queue receiving one message a minute is quiet for any given 5-second window about **92%** of the time. Every one of those runs stops immediately, having collected nothing, without `job_timeout_sec` ever being approached.

Which setting to reach for depends on whether messages **wait on the queue** between runs.

=== "Messages accumulate (normal case)"

    The queue holds a backlog, so `MQGET` returns immediately and the default settings drain it at full speed. `wait_interval_ms` only has to outlast jitter *within* the drain, not the producer's cadence — the default `5000` is ample, and the run ends seconds after the backlog is exhausted. Leave `stop_when_empty: true` and schedule as often as you need the data.

=== "Messages do not accumulate"

    If the queue is kept near-empty — a short `MQMD.Expiry` on the messages, or another consumer taking them — nothing is waiting when a run starts, so the consumer must be **attached when each message arrives**. Set `stop_when_empty: false` with a `job_timeout_sec` sized to the collection window you want. Two consequences: every run then lasts the full deadline, and the MQ syncpoint stays open for that entire time, so check the queue manager has no transaction timeout shorter than it.

!!! warning "Keep `job_timeout_sec` below the DAG's schedule interval"
    With `stop_when_empty: false` a run occupies its whole window. Set `job_timeout_sec` to `1800` on a `*/30` cron and — once pod scheduling and image pull are added — the next run starts while the current one still holds the queue open, putting two competing consumers and two open syncpoints on the same queue. Leave headroom.

---

## 🩺 Diagnosing a run that collected nothing

Every run logs the queue's state before consuming. Read this line first:

```text
Queue 'MY.QUEUE' before collection | type=QLOCAL | current_depth=417 | open_input_count=1 | get_inhibited=False
```

| What you see | What it means |
|---|---|
| `current_depth` above 0, `open_input_count` = 1 | Messages are there and ours to take. If the run still collected nothing, look at `wait_interval_ms` |
| `open_input_count` above 1 | Another consumer is competing for the same messages; MQ `get` is destructive, so this run only gets what it wins |
| `get_inhibited=True` | The queue manager will hand over nothing however long the run polls. Needs `ALTER QLOCAL(...) GET(ENABLED)` |
| `current_depth=0` | Nothing is waiting. Either the producer is idle, or messages are not surviving on the queue — see [Tuning the polling window](#tuning-the-polling-window) |
| `current_depth=None` | The attribute does not exist on this object, which is different from a depth of zero. Normal for an alias — the following line names what it resolves to |

When the configured name is an **alias**, the target is resolved and probed in turn:

```text
'MY.ALIAS' is an alias resolving to queue 'QL.TO.REAL.QUEUE'.
Queue 'QL.TO.REAL.QUEUE' (target of 'MY.ALIAS') before collection | type=QLOCAL | current_depth=417 | ...
```

!!! danger "An alias over a **topic** cannot be consumed reliably"
    If the alias resolves to a topic rather than a queue, opening it creates a **non-durable subscription** that lives only as long as the handle. The run can receive only what is published inside its own polling window; nothing is retained between runs, and messages published while no run is connected are **unrecoverable**. The source warns about this explicitly. No `wait_interval_ms` or `job_timeout_sec` value fixes it — ask your MQ administrator for a durable administrative subscription delivering into a real local queue, and point the config at that queue.

---

## 🔒 TLS

The source supports a **TLS client connection**. Set `ssl_cipher_spec` to the CipherSpec configured on the SVRCONN channel (this is what enables TLS) and `ssl_key_repository` to the path stem of the client key database (`.kdb`) without the file suffix. The queue manager and channel must be configured for TLS on the server side, and the client key repository must trust the queue manager's certificate.

!!! info "TLS fix"
    Versions up to and including **el-fmk 1.1.0** built the client-connection descriptor with the channel constants read from the wrong MQI module, so **every** TLS connection failed with an `AttributeError` that the retry loop reported as a generic `Unable to connect ... after 3 attempts`. Upgrade if you see that message with `ssl_cipher_spec` set.

---

## 🧪 Multiple Queues

You can consume multiple queues in a single EL task by adding more entries to `ibm_mq_queue`. Each queue maps to its own destination table:

```yaml
      ibm_mq_queue:
        - table_name: mes_events
          queue_name: MES.EVENTS.QUEUE
          message_format: xml
          max_messages: 500
          job_timeout_sec: 120
          ack_mode: manual
        - table_name: integration_payloads
          queue_name: INTEGRATION.PAYLOADS.QUEUE
          message_format: json
          max_messages: 200
          job_timeout_sec: 60
          ack_mode: manual
```

In Airflow, each queue is run as a separate task via `table_index`.

!!! note "Point-to-point only (for now)"
    Only `messaging_model_type: p2p` (queue consumption) is implemented. `pub_sub` is accepted in config for forward compatibility but raises at runtime.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
