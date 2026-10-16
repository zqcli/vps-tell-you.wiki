[中文](Quick-Start) · **English**

# Quick Start: your first server in two minutes

**Purpose**: starting from an empty ledger, add one server with its cost and due date so the app can tell you how many days are left. No account is needed and nothing connects to your server.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/add-server.gif" alt="Adding a server" width="280">

## Steps

1. Open the app and switch to the **Servers** tab. An empty ledger shows "Your first VPS starts here".
2. Tap **Add Your First Server** (later you can use the **Add Server** `+` at the top right).
3. Under **Basic details** fill in **Server name**, for example `HK-01`. This is the **only required field**; everything else can be added later.
4. Tap the **Provider** row to open the full-screen **Choose a Provider**. Type in **Search providers** (Chinese and English names and aliases work, for example "Bandwagon" or "AWS") and tap a result to return to the form. If yours isn't listed, choose **New Provider…**, or leave it as **None**. See [Providers](Providers-EN).
5. Under **Cost details**:
   - set **Billing type** to **Prepaid** (the usual VPS that renews every cycle);
   - enter the price of one cycle in **Renewal amount** and pick the **Original currency** (USD / CNY / EUR) next to it;
   - pick a **Renewal cycle** such as `Every month`, `Every 3 months` or `Every year`;
   - tap **Start date** and choose a date. **Due date** is calculated as start date plus cycle (you can still change it).
6. To record the specs, expand **Hardware details** and fill in vCPU, memory, disk, traffic and IPv4 / IPv6 / Hostname (all optional).
7. Tap **Save**. The server appears in the list with its provider logo and "Expires in N days".

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/servers.png" alt="Server list" width="260">

## What next

- **Tap the server** to open its details: due date, remaining value, hardware.
- **Expiry reminders**: every server defaults to reminders 7 / 3 / 1 days ahead at 09:00, but you must allow system notifications once: **Settings › Notification Access › Allow Notifications**. See [Reminders](Reminders-EN).
- **After you renew**: tap the `+` next to **Payments** in the details to record it and move the due date forward. See [Costs and Payments](Costs-and-Payments-EN).
- **Log in over SSH**: save a password or key in **Settings › Keys & Security**, then set up SSH on the server. See [SSH Terminal](SSH-Terminal-EN).
- **Back up early**: your data lives only on this device, so export a copy from **Settings › Ledger Backup & Restore**. See [Backup and Restore](Backup-and-Restore-EN).

## Just looking around?

The empty-ledger screen also offers **View Demo Data First**. After you confirm, 4 records marked "Demo" are added. They use reserved addresses, **never connect to anything** and don't schedule reminders; you can [archive](Servers-EN) them any time. Demo data can only be loaded into an empty ledger.

## Common problems

- "Enter Server name": the name can't be empty.
- "The due date must be after the start date": check the two dates.
- Not sure about the cost yet: set **Billing type** to **Unknown**. Unknown costs are left out of totals and are never treated as 0.

More in [Servers](Servers-EN) and the [FAQ](FAQ-EN).
