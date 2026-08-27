
# 🛠️ Connecting to On-Premise Databases

This guide outlines how to configure EL Framework to connect to **on-premise databases**. For general usage, see the [SQL Database Source guide](./sql_database.md).

---

## 🌐 Network Context

!!! success "Internal-Only Access"
    The EL Framework is hosted within **Stellantis’ private network**.  
    Connections are restricted — **no exposure to the internet**.

---

## 🔁 xP (ex-PSA) On-Premise Databases

- Typically, hostnames end with `.inetpsa.com`.
- Used across xPSA legacy systems.
  
✅ For DLT hosted in **Azure**, **no action** is needed — the connectivity is **pre-configured**.

---

## 🔁 xF EU On-Premise Databases

- Hostnames typically use **private IPs**, starting with `10.` (e.g., `10.52.54.16`).

### 🧩 Step 1: IP Address Replacement

When configuring access from Azure-hosted DLT:

- Replace any IP starting with `10.` with **`21.`**.

!!! success "NAT Translation"
    This is required due to **NAT (Network Address Translation)**.  
    Internally, `10.x.x.x` is translated to `21.x.x.x`.

---

### 🔐 Step 2: Request Firewall Access

If the connection fails, you may need to **open the firewall** for your ELT environment.

📩 Submit a request via **DriveIT**:  
👉 [Firewall Request Form](https://fiatchrysler.service-now.com/driveit?id=sc_cat_item&sys_id=7148c8c4dbaa0f00f7a2ffd31d961905)

**Instructions:**

1. Select **Request Type** → `Firewall`
2. Add this comment:  
   `"Firewall opening requests for ELT Framework and converged data projects"`
3. Upload a properly filled [request template (Excel)](FIREWALL_openings_request.xlsx)

![DriveIT Form Example](../images/firewall_driver_it.png)

**In the Excel file:**

- Fill **two lines** per datasource:
  - One for **DLT Stage CIDR**
  - One for **DLT Prod CIDR**
- Include **target IP + port** for each

🧾 Example:  
[View Example (Multiple Datasources)](FIREWALL_openings_request_example.xlsx)

---

### 🔍 Step 3: Test the Connection (Optional)

Before submitting the firewall request, test the connection from your machine:

#### PowerShell (Windows)
```powershell
Test-NetConnection -ComputerName <host_or_ip> -Port <port>
```

📌 Example:
```powershell
Test-NetConnection -ComputerName 21.163.114.87 -Port 1528
```

✅ If `TcpTestSucceeded: True` → port is accessible.

---

## 🌎 xF NA On-Premise Databases

These are accessed via **DLT hosted in AWS**.

✅ Connectivity is **pre-configured** — no additional setup is required from the project team.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
- [Schema and data contracts](../schema_contract.md) — control schema drift
