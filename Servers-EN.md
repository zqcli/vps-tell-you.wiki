[中文](Servers) · **English**

# Servers

**Purpose**: servers are the heart of the ledger. Each record stores a name, provider, purpose, region, operating system, hardware specs, IPv4 / IPv6 / hostname, billing type and due date. This page explains how to add and edit servers, organize groups and favorites, search / filter / sort, use swipe and long-press shortcuts, and what "archive" really means.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/servers.png" alt="Server list" width="250"> <img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/servers-dark.png" alt="Dark theme" width="250"> <img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/detail.png" alt="Server details" width="250">

## 1. Add and edit a server

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/form.png" alt="Add Server form" width="250"> <img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/provider-picker.png" alt="Choose a Provider" width="250">

**Add**: tap `+` (**Add Server**) at the top right of the Servers tab. **Edit**: open the server's details and tap **Edit** at the top right; the hardware card also has **Edit Hardware**.

1. **Basic details**
   - **Server name** (required, 1–80 characters);
   - **Provider**: opens the full-screen **Choose a Provider**. You can use **Search providers**, choose **None**, or choose **New Provider…** (when what you type doesn't exactly match an existing entry, **New Provider “xxx”** appears at the top). The sections are **In use**, **My providers** and **Directory**. Your choice is only created / linked when you tap **Save**; canceling the form leaves no trace. See [Providers](Providers-EN);
   - **Group**: an existing group or **Ungrouped** (groups are managed in Settings, see below);
   - **Purpose**, **Region**, **Operating system**: free text, optional.
2. **Hardware details** (tap the header to expand / collapse; all optional, leave blank if unknown)
   - **vCPU count**: use the stepper, or tap the number to type it (1–65,536); **Set Unknown** clears it;
   - **Memory**, **Disk**, **Traffic**: enter a number and choose the unit **B / MiB / GiB / TiB**. Units are always **base 1024**; up to two decimals;
   - **Traffic period**: **Per month / Per quarter / Per year** or **Not set** (new records default to monthly). The period is independent of the capacity unit;
   - **Unlimited traffic**: turn on only if the provider states unlimited traffic;
   - **IPv4**, **IPv6**, **Hostname**: three **independent, optional** fields that never overwrite each other. IPv4 such as `192.0.2.1` (all-zero isn't allowed); IPv6 such as `2001:db8::1` **without brackets or a zone**; hostname without protocol, port or path. A dual-stack machine can have both IPv4 and IPv6. The list, Copy Address and the default SSH / TCP address use the first non-empty one of IPv4 → IPv6 → Hostname.
3. **Cost details**
   - **Billing type**: **Prepaid** (renews every cycle), **Metered** (a monthly estimate only), or **Unknown**;
   - **Renewal amount** (shown as **Monthly estimate** for metered): `0` means free, choose Unknown if unsure; up to two decimals;
   - **Original currency**: USD / CNY / EUR;
   - **Renewal cycle** (prepaid): every 1 / 3 / 6 months, every year, every 24 / 36 months;
   - **Start date**, **Due date** (prepaid): choose with the date wheel, or tap **Set Unknown**. **Due date defaults to start date + renewal cycle**, with month-ends and leap days anchored to the original start day. Once you pick a different due date manually, it stops updating automatically;
   - After a renewal payment has been recorded, the billing type, cycle and dates are **locked** (tapping explains why) so they can't contradict the payment history. To change the term, record a renewal or delete the payment.
4. **Notes** (up to 4,000 characters): **not encrypted**, so don't store passwords, keys or tokens. **Notes are also not part of JSON backups.**
5. Tap **Save**.

> Unknown costs are left out of totals and are never treated as 0. The "specification" text is generated from the hardware; a hand-written specification from an older version is kept if there is no matching hardware yet.

## 2. Server details

Tap a row to open its details. Main areas:

- Header: provider logo, name and due status. At the top right: the **star** (add to / remove from favorites), **Edit** and **More Actions** (Copy Address, **Use for Remaining-Value Estimate**, **Archive Local Record**).
- **Costs and due date**: renewal amount, cycle, due date, plus **Value left / Days left / Daily**; **Payments** (the `+` on the right records one), **Estimate**, **Reminders & Usage Plan**.
- **Connections and controls**: **SSH**, **SFTP Files**, **TCP Test**, **Power**, and **SSH Connection Settings** (its subtitle shows `user@host:port`, followed by `· via proxy name` when a proxy is used).
- **Hardware details**, **Basic details** (OS, group, purpose, region, notes) and **Provider**.

For archived and demo records the connection rows are dimmed and tell you why. If SSH isn't set up, tapping SSH / SFTP offers **Set Up**.

## 3. Search, filter, sort

- **Search field** ("Search name, address, provider, purpose, or region"): also matches hardware IPv4 / IPv6 / hostname; an IPv6 address is found in any valid spelling.
- **Chips**: **All**, **Favorites**, **Expiry checks** (prepaid and expired or due within 30 days), and one chip per group that has servers.
- **Filters** (the **Filters** chip with the sliders icon): combine **Group**, **Due status** (**All statuses**, **Expired**, **Due in the next 30 days**, **Cost / due date unknown**) and **Sort**. The bottom button shows how many servers will be shown; **Reset** restores the defaults.
- **Sort** (next to the list title): **Favorites first** (default), **By due date**, **By name**, **By last updated**.
- With no filter active, three metrics sit above the list: **Expired**, **Due in 30 days** and **Monthly cost reference**. Tapping the first two jumps to **Expiry checks**.
- The server list has **no pull-to-refresh** and never probes whether a server is online; the ledger is on the device, so changes show up immediately. Only when reading the ledger fails does a notice with a **Reload** button appear at the top of the list.
- If nothing matches, tap **Clear Filters**.

## 4. Groups and favorites

- **Groups**: **Settings › Manage Groups**. `+` **Add Group** at the top right; each group's actions menu has **Rename**, **Move Up**, **Move Down** and **Delete Group**. Deleting a group moves its servers (archived ones too) to **Ungrouped**; server details and payment history are kept and remote servers aren't touched. **Ungrouped** is the default group and can't be deleted. Group names must be unique.
- **Favorites**: the star in the details, the **Favorites** (**Remove from Favorites**) button revealed by swiping left, or **Add to Favorites / Remove from Favorites** in the long-press menu. The default sort puts favorites first.

## 5. Swipe and long-press

The hint under the rows reads "Swipe or long-press a server for quick actions":

- **Swipe left** reveals two buttons: **SSH** (only for records that are neither archived nor demo) and **Favorites** (**Remove from Favorites** if it already is one).
- **Swipe right** reveals **Duplicate**, see "Duplicate a server" below.
- **Long-press** opens a menu: **Copy Address** (if there is an address), **Connect with SSH** (not archived, not demo), **Record Payment** (prepaid with complete data), **Add to Favorites / Remove from Favorites**, **Duplicate**, **Archive**.
- A plain tap opens the details.
- **Archive isn't a swipe button**; it lives only in the long-press menu and the details' More Actions, and always asks for confirmation.

### Duplicate a server

When you buy a second machine of the same kind, prefill it from an existing record:

1. In the server list, **swipe that row to the right** and tap **Duplicate**, or **long-press** it and choose **Duplicate**. (For archived and demo records, or while the ledger can't be modified, the long-press menu has no Duplicate and the swipe button is dimmed.)
2. A fresh **Add Server** form opens with the name prefilled as "original name copy" (a long original name is shortened so the result stays within 80 characters).
3. Adjust what you need and tap **Save**. **Nothing is written until you tap Save**; closing the form leaves no trace.

| Copied | Not copied |
| --- | --- |
| Provider, group, region, purpose, operating system | **IPv4 / IPv6 / hostname** (they differ per machine; enter them again) |
| Hardware details (vCPU, memory, disk, traffic and period) | **Start and due dates** (they belong to that purchase; enter them again) |
| Cost: billing type, renewal amount, original currency, renewal cycle | **Notes** |
| | Payments and service periods |
| | SSH settings, credentials, proxy choice and host trust |
| | Reminder rules, favorite / archived state |

After saving, the new server's details open. For a prepaid server don't forget to add the start / due date, otherwise it shows "Due date unknown".

## 6. Archive and restore

- **Archive** (**Archive** in the long-press menu, or in the details **More Actions › Archive Local Record**): a confirmation appears first. After you confirm, the record is **hidden** from the list and the current cost statistics, payment history is kept, and a message says "Archived. Remote resources and billing are unchanged." The message has an **Undo** button; use it right away if it was a mistake.
- **Restore**: **Settings › Archived Records**, then **Restore Record** next to the entry. Restoring only puts it back in the list; it **doesn't start or renew the service**.
- **Archive ≠ cancel**: archiving only changes what this device shows. It **doesn't shut down or destroy the server, cancel renewal or stop provider billing**. To stop being billed, cancel with the provider.
- There is **no** way to permanently delete a server in the app. Connection, reminder and payment entry points are unavailable for archived records, but their payment history is kept.

## 7. Demo data

On the empty-ledger screen, **View Demo Data First** adds 4 "Demo" records after you confirm (reserved addresses, no real connections, no reminders). It only works on an empty ledger; archive the records one by one when you no longer need them.

## Tips and limits

- Names, purposes and similar text aren't translated; they're stored as you typed them.
- An address can't contain a protocol (`https://`), username or port.
- A blank amount shows "—", meaning unknown or not applicable, not free.
- There is no bulk import or provider-panel sync: servers are added by hand, or restored into an empty ledger via [Backup and Restore](Backup-and-Restore-EN).

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The Save button doesn't respond | Local data is loading or busy. Wait; if a read-failure notice with **Reload** is at the top of the list, tap it |
| Pulling down on the list does nothing | The server list has no pull-to-refresh; the ledger is on the device and changes show immediately |
| I can't find Archive when swiping | Archive is in the long-press menu; swiping left gives SSH and Favorites, swiping right gives Duplicate |
| "Billing type, cycle, and dates are locked because payments exist" | See [Costs and Payments](Costs-and-Payments-EN); delete the latest payment first if you really need to change them |
| A server is missing | Clear the filters; check **Settings › Archived Records** |
| A provider logo doesn't show | See [Providers](Providers-EN) and the [FAQ](FAQ-EN) |
