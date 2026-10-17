[中文](Backup-and-Restore) · **English**

# Backup and Restore

**Purpose**: export the ledger as one JSON file for safekeeping or for moving to a new phone, and restore it into the **empty ledger** of the new device. A backup covers ledger records only, **contains no credentials**, and is **not encrypted**, so treat it as a sensitive file.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/settings.png" alt="Settings" width="250">

> **Must read**
> - A JSON backup is **plain text**: server names, addresses, purposes, costs and so on are readable, and any sensitive text you typed into those fields is exported too.
> - **Not included**: passwords, private keys, passphrases, tokens, credential details, SSH settings, **saved proxies and their passwords**, host trust, command snippets, server notes and payment notes, reminder rules, notification schedules, preferences such as appearance / language, and the provider directory cache.
> - Restore works **only into an empty ledger**; it never overwrites or merges existing data.
> - Data lives only on the device; the Android build disables system backup and iOS Keychain items don't sync. **Moving to another device relies on this JSON file**, so export regularly.

## 1. Export

Where: **Settings › Ledger Backup & Restore**. The top of the page says "Unencrypted JSON · Format v2" and lists what is and isn't included.

1. Tap **Preview Export**.
2. In **Export preview**, check the scope: providers, servers (including archived), groups, payments (including voided), service periods, and "Backup created".
3. Tap **Share Unencrypted Backup** (on phones this opens the system share sheet; platforms without sharing show **Save JSON Backup** and let you choose a location). The file is named like `vps-tell-you-ledger-2026-10-16.json`.
4. A share result only means you picked an action; it **doesn't prove delivery**. Cancel and unknown outcomes are reported honestly and the preview stays. Confirm in the destination app that the file really was saved.

Included: providers (name and directory link), groups, the servers' ledger fields (name, provider, address, region, purpose, OS, hardware details, cost, due date, favorite / archived state), service periods, payments with their voided flags, and the manual reference rates, all with stable IDs.

The export validates itself first; if validation fails, nothing is saved or shared and the ledger is untouched. The size limit is 10 MiB.

## 2. Restore

Same page, in the restore area:

1. Make sure the ledger is **empty**: no servers, groups, payments or service periods (a fresh install is). If records exist, restore is refused with "The destination ledger already contains …".
2. Tap **Choose Backup File** and pick the backup in the system file picker.
3. In **Restore preview**, check the numbers of servers / groups / payments / service periods / providers and the backup time.
4. Tap **Restore to Empty Ledger**, then **Restore** in the **Restore to this empty ledger?** dialog.

What restore does:

- It keeps original IDs, amounts and voided payment states; **the manual reference exchange rates are replaced** by the backup's.
- Notes, SSH connection settings, credentials, host trust, command snippets and reminder rules are **not restored**; imported servers get **reminders turned off**; this device's language and appearance preferences **stay as they are**.
- Restore **never connects to any server** and never renews anything. On success you see "Ledger restored. Set up connections and reminders again."
- The whole restore runs in one database transaction: if any step fails, everything is rolled back and existing data is unchanged.
- Backup formats **v1 and v2** are accepted (new exports are v2). The file must be complete, within 10 MiB, and have no more than 20,000 rows per collection; types, dates, amounts, duplicate IDs, references and financial consistency are validated. Corrupt files, or files from a future version, are clearly rejected without harming existing data.
- The provider directory (logos, descriptions) isn't in the backup; the app downloads it again after a restore.

## 3. Moving to a new phone, step by step

1. **Old phone**: **Settings › Ledger Backup & Restore**, export the JSON, and move it to the new phone or a computer in a **trusted** way (AirDrop, Files, a cable…). Don't drop it into a public drive or a chat group.
2. **Note what won't move**:
   - SSH passwords / private keys (take them from your own password manager; this app can't export them);
   - each server's SSH settings (address, port, username, which credential, whether it uses a proxy);
   - the proxies saved under **Settings › Proxies** (name, type, host, port, username) and their passwords: none of it is in the backup;
   - trusted hosts (the new phone re-verifies host keys on first connect);
   - command snippets, server notes and payment notes (copy them by hand if needed);
   - reminder settings, appearance and language.
3. **New phone**: install the app as in [Install](Install-EN) and **don't add any data yet**; keep the ledger empty.
4. **Settings › Ledger Backup & Restore › Choose Backup File**, check the preview and **Restore to Empty Ledger**.
5. Then, on the new phone:
   1. re-add credentials in **Settings › Keys & Security**;
   2. if you need a proxy, add it again under **Settings › Proxies** first (password included);
   3. for each server that needs SSH / SFTP, set **SSH Connection Settings** in its details and pick the credential and the **Proxy**;
   4. **verify the host fingerprint independently** on the first connection (see [SSH Terminal](SSH-Terminal-EN));
   5. allow notifications in **Settings › Notification Access**, tap **Check Again**, and turn reminders back on per server (see [Reminders](Reminders-EN));
   6. recreate command snippets if you need them.
6. When everything works, **delete the JSON copies left along the way** (they're plain text). Deal with the old phone's data only after you've confirmed the new phone is fine, and **don't "clean up" by uninstalling**; keep the backup file first.

## Tips and limits

- Re-signing a free-account iOS build every 7 days keeps the bundle id, so your data stays and no restore is needed; still, exporting a copy beforehand is wise.
- Merging two ledgers isn't supported; restore is for an empty ledger only.
- The file holds plain-text information; decide for yourself whether to keep it in an encrypted container.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| "Restore requires an empty ledger" / "The destination ledger already contains …" | Restore on a fresh install with no data; don't clear data to "empty" it |
| "Couldn’t read or validate the file" | Choose a complete v1 / v2 JSON backup within 10 MiB; existing data is unchanged |
| "Unsupported ledger backup format or version" | The backup comes from a newer version; update the app first |
| No reminders / can't SSH after a restore | Expected: those aren't in the backup; redo them as in section 3, step 5 |
| Export says "Export validation failed" | The ledger is untouched; retry. If it persists, report it in [Issues](https://github.com/zqcli/vps-tell-you/issues) (don't paste backup contents) |
