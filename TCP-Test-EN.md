[中文](TCP-Test) · **English**

# TCP Test

**Purpose**: from your phone, check whether a "host + port" accepts a TCP connection. Use it to quickly tell whether a server port is open, whether a network or firewall is blocking it, and whether IPv6 is reachable. It **only tries to open a connection and sends no data**.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/tcp.png" alt="TCP Test" width="260">

> **Reachable ≠ healthy**: a successful TCP connection only means the port accepted a connection at this moment. It **doesn't mean SSH login works or that the service is healthy**. The result reflects only this test, not ongoing status.

## Steps

1. Open it in one of two ways:
   - **Tools › TCP Connection Test** (a blank form with port 22);
   - a server's details › **Connections and controls › TCP Test** (prefilled with that server's address and its SSH port, or 22 if none is set). Archived / demo records can't use it.
2. Enter **IP / domain** and **Port**. Accepted forms:
   | Input | Meaning |
   | --- | --- |
   | `example.com` | A domain; the port comes from the port field |
   | `192.0.2.10` | IPv4 |
   | `2001:db8::1` | IPv6; it is **never** split as `address:port` |
   | `[2001:db8::1]` | IPv6 in brackets |
   | `example.com:443`, `192.0.2.10:2222` | host:port; the port moves into the port field when you start the test |
   | `[2001:db8::1]:22` | IPv6 with a port; brackets are required |
   A link-local IPv6 may carry a zone, such as `fe80::1%en0`. Don't write a protocol (`https://`) or a path. Ports run from 1 to 65,535.
3. (Optional) Decide the route with the row in the **Proxy** section; the default is **Direct** (no proxy). Tap it to open **Choose Proxy**:
   - **Direct**: test straight from this device;
   - a saved proxy (managed under **Settings › Proxies**, see [SSH Terminal](SSH-Terminal-EN)): the test goes through that proxy, and its password is read from the device's secure storage;
   - **Enter Proxy…** (a temporary proxy): opens the **Temporary Proxy** form (**Type**: SOCKS5 / HTTP / HTTPS, **Host**, **Port**, **Username (optional)**, **Password**); tap **Use This Proxy**. A temporary proxy is **used for this test only, isn't saved, and its password isn't stored**.
   If a configured proxy can't be used (deleted, password missing, and so on) you get an error right away; the app **never quietly tests directly instead**.
4. Tap **Start Test**. The page shows "Testing …"; one test lasts up to **10 seconds** (the page says so). Tap **Cancel Test** to stop it.
5. Read the **Result**:

   | Result | Meaning |
   | --- | --- |
   | **TCP connection succeeded** | The other side accepted the connection. It lists the **Target**, the **Route** (**Direct** or **Via proxy …**), the **Actual address** (the IP and family actually used; a domain may resolve to IPv4 or IPv6; through a proxy this row is called **Proxy address**), the **Source** (TCP connection test from this device, or "through a proxy" when one was used), **Finished (device)** time and **Elapsed** |
   | **Connection refused** | The host is up but nothing listens on that port, or it actively refused |
   | **Connection timed out** | No answer within 10 seconds: typical for a firewall dropping packets, a wrong address or an offline server |
   | **Connection failed (network or address unavailable)** | Your network is down, the name can't be resolved, or that address family is unavailable |
   | **Test canceled** | You canceled it, changed the target, left the page, or the app went to the background |

   A failure through a proxy adds a **Reason** row that explains the proxy part in one sentence (for example "Couldn’t connect to the proxy", "The proxy rejected the username or password", "The proxy can’t reach the target host"), and the result row has **Details ›** on its right that opens **Error Details** (failing step, target, proxy, time and the original error with sensitive data removed; **Copy Details** copies it). A test you canceled yourself has no such button.

## Tips and limits

- **A success through a proxy only proves the proxy can reach the target**, not that your phone can reach it directly (the result carries the same note). How proxies behave (SOCKS5 remote DNS, HTTPS proxy certificate validation, fail-closed) is described under "Connecting through a proxy" in [SSH Terminal](SSH-Terminal-EN).
- One target at a time: no batch scanning, no UDP, no ping.
- Changing the target, leaving the page or backgrounding the app cancels the current test.
- Testing over IPv6 needs your phone's network to support IPv6; a failure isn't necessarily the server's fault.
- The app never probes on a schedule and never decides a server is "online / offline"; statuses in the list come only from the due dates you entered.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| "Enter an IP address or domain without a protocol, port, or path" | Remove `https://` and paths; put the port in the port field or use `host:port` |
| "Enter a valid IPv6 address" | What's inside the brackets must be a valid IPv6 address |
| "Enter a port from 1 to 65,535" | Check the port number |
| It succeeded but SSH login fails | TCP only proves the port is open; check the username, credential and host key, see [SSH Terminal](SSH-Terminal-EN) |
| Timeouts | Check the server firewall / security group, the port number and your carrier network |
