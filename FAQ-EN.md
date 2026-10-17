[中文](FAQ) · **English**

# FAQ

**Purpose**: the questions people hit most often, with answers, on one page. If yours isn't here, ask in [Issues](https://github.com/zqcli/vps-tell-you/issues) (please don't paste passwords, private keys, real IP addresses or backup contents).

## Contents

1. [The app won't open after a week](#1-the-app-wont-open-after-a-week)
2. ["Couldn't open the local ledger": can I clear the data?](#2-couldnt-open-the-local-ledger-can-i-clear-the-data)
3. [A provider logo is missing](#3-a-provider-logo-is-missing)
4. ["Host Key Changed": what do I do?](#4-host-key-changed-what-do-i-do)
5. [Why doesn't archiving stop billing?](#5-why-doesnt-archiving-stop-billing)
6. [Does "Record Payment" really pay?](#6-does-record-payment-really-pay)
7. [How do I move to a new phone?](#7-how-do-i-move-to-a-new-phone)
8. [Why can't I see or copy a saved password?](#8-why-cant-i-see-or-copy-a-saved-password)
9. [I didn't get an expiry reminder](#9-i-didnt-get-an-expiry-reminder)
10. [The costs overview shows "—" or a missing-rate warning](#10-the-costs-overview-shows--or-a-missing-rate-warning)
11. [SSH won't connect](#11-ssh-wont-connect)
12. [How long does the terminal last when I switch apps?](#12-how-long-does-the-terminal-last-when-i-switch-apps)
13. [The command didn't run after "Send"](#13-the-command-didnt-run-after-send)
14. [Android says the signature doesn't match when updating](#14-android-says-the-signature-doesnt-match-when-updating)
15. [Is my data uploaded?](#15-is-my-data-uploaded)
16. [How do SSH / SFTP / TCP use a proxy, and can it quietly go direct?](#16-how-do-ssh--sftp--tcp-use-a-proxy-and-can-it-quietly-go-direct)
17. [A failure shows only one sentence; how do I see the original error?](#17-a-failure-shows-only-one-sentence-how-do-i-see-the-original-error)
18. [After `exit` it says "You left the SSH session". Is that an error?](#18-after-exit-it-says-you-left-the-ssh-session-is-that-an-error)
19. [Why is there no pull-to-refresh in the server list, and where is Archive when I swipe?](#19-why-is-there-no-pull-to-refresh-in-the-server-list-and-where-is-archive-when-i-swipe)

---

### 1. The app won't open after a week

An iOS app signed with a free Apple ID is valid for only **7 days**; after that, tapping the icon closes it or does nothing. This is **not** data corruption. Connect the phone to your Mac and run `flutter run --release -d <device ID>` again from the repository folder. It installs over the old app and keeps all data. Don't delete the app. See [Install](Install-EN).

### 2. "Couldn't open the local ledger": can I clear the data?

**No.** The app tells you "Your existing data is still there". Check device storage and permissions, then choose **Try Again**; if you used a newer version before, open the app with that version or later. Clearing data or reinstalling deletes the ledger and the credentials. If you must act, first find a way to keep the data files or a backup.

### 3. A provider logo is missing

An initial-letter avatar can mean three things: ① the directory isn't downloaded yet (offline, or a fresh install): go online and choose **Check for Updates** under **Settings › Providers › Provider Directory**; ② the entry has no logo at all (such as `rfchost`, `cloudsilk`); ③ your provider is custom and has no directory link. Missing logos are retried automatically on the next check. See [Providers](Providers-EN).

### 4. "Host Key Changed": what do I do?

It means the host key for that host and port differs from the one you confirmed earlier. The server may have been reinstalled or given a new OS image, or it could be a man-in-the-middle attack. The app has blocked authentication, so **your password was not sent**. First tap **Reject Connection**, then check the new fingerprint through an independent source such as the provider console (for example by running `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the server). Only if you caused the change yourself, choose **Start Independent Verification** and update trust. There is no "ignore and connect", on purpose. See [SSH Terminal](SSH-Terminal-EN).

### 5. Why doesn't archiving stop billing?

"Archive" only hides the record from this device's list and statistics. It does **not** notify, shut down or cancel any service, and the app has no ability to touch your provider account. The confirmation reads "This doesn’t stop or destroy the server, and it doesn’t stop provider billing". To stop being billed, cancel renewal in the provider's panel. Restoring an archived record (**Settings › Archived Records › Restore Record**) likewise doesn't start or renew the service.

### 6. Does "Record Payment" really pay?

No. A payment is **local bookkeeping**: the app never pays a provider or anyone else and doesn't change the provider's auto-renewal. You pay at the provider first, then record it here so the due date moves forward. See [Costs and Payments](Costs-and-Payments-EN).

### 7. How do I move to a new phone?

Export JSON in **Settings › Ledger Backup & Restore** on the old phone and restore it into the **empty ledger** of the new one. The backup is plain text and has no credentials, so passwords / keys, SSH settings, host trust, reminders and snippets must be set up again. The full steps are in [Backup and Restore](Backup-and-Restore-EN).

### 8. Why can't I see or copy a saved password?

By design: secrets live only in the device's secure storage, never enter the database, backups or logs, and there is no copy or export option. A login password can only be shown briefly (at most 20 seconds) in **Credential Details** through **Verify Device to View Password**; a private key is never shown, only its public-key fingerprint. The Linux build can't reveal it. If you forgot the password, reset it with your provider and save the new one via **Edit Credential**.

### 9. I didn't get an expiry reminder

Check in order: ① does **Settings › Notification Access** say "Allowed"? If not, tap **Allow Notifications**; ② are reminders on for that server, and is it prepaid, with a due date, not archived and not a demo record? ③ did you **Save** the rule? ④ is it beyond the iOS 64 / Android 256 limit (shown as "Not covered")? ⑤ battery saving / focus mode, or you traveled to another time zone and haven't opened the app. See [Reminders](Reminders-EN).

### 10. The costs overview shows "—" or a missing-rate warning

"—" means **unknown or not applicable, not free**: the server lacks a date or cost, or metered billing has no remaining value. A missing-rate warning means some USD / EUR amounts can't be converted to the display currency; enter the rates by hand in **Settings › Currencies & Reference Rates** (the app never fetches rates). Parts without a rate are never counted as 0.

### 11. SSH won't connect

First use the [TCP Test](TCP-Test-EN) to see whether the port is open; then check the address, port, username and credential in **SSH Connection Settings**; demo and archived records can't connect; an encrypted key needs its passphrase. The meaning of each error is in the troubleshooting table of [SSH Terminal](SSH-Terminal-EN).

### 12. How long does the terminal last when I switch apps?

Switching to the background doesn't disconnect right away: iOS asks the system for a short stretch of background time (the system decides, usually about 30 seconds) and Android keeps the session for a fixed 30 seconds. If you come back in time the terminal simply continues; otherwise the session ends cleanly with "SSH session to … ended because the app stayed in the background", the terminal page closes, and nothing reconnects or replays input. SFTP works the same way, and transfers still running are canceled. The app has no promise of staying alive in the background (Android has no foreground service). For long jobs use `tmux` or `screen` on the server, then reconnect and `tmux attach`. See [SSH Terminal](SSH-Terminal-EN).

### 13. The command didn't run after "Send"

**Send** sends the draft exactly as is and **doesn't add Enter**; to run it, use **Send and Execute** (which adds one Enter). If the draft text itself contains a newline, even **Send** may run it immediately, and the panel warns about that. A successful send only means it was written locally; check the remote result yourself.

### 14. Android says the signature doesn't match when updating

The current release build is signed with your computer's debug key, so a build from another computer can't install over it. **Don't uninstall** (the Android build disables system backup, so you'd lose the data): go back to the original build computer, or export a JSON backup first and then migrate. See [Install](Install-EN).

### 15. Is my data uploaded?

No. The ledger stays on the device, with no account, cloud sync, telemetry or ads. The only thing the app downloads on its own is the public provider directory (a GET request carrying no ledger information); every other network access is an SSH / SFTP / TCP connection you start yourself. See [Security and Privacy](Security-and-Privacy-EN).

### 16. How do SSH / SFTP / TCP use a proxy, and can it quietly go direct?

No, it never goes direct on its own. First add a SOCKS5 / HTTP / HTTPS proxy under **Settings › Proxies** (in the Security section; the password lives only in the device's secure storage and isn't in backups), then pick it in the **Proxy** section of the server's **SSH Connection Settings**. The terminal and SFTP share one connection, so both go through it. The TCP Test page has a **Proxy** section too, where you can choose a saved proxy or **Enter Proxy…** (temporary, not saved). If a configured proxy can't be used (deleted, password missing, unreachable, authentication failed, invalid HTTPS proxy certificate) the connection simply fails and **never falls back to direct**. SOCKS5 resolves domain names at the proxy. A proxy that an SSH configuration still uses can't be deleted; switch that configuration to another proxy or **Direct** first. See "Connecting through a proxy" in [SSH Terminal](SSH-Terminal-EN).

### 17. A failure shows only one sentence; how do I see the original error?

Tap the red banner, or the **Details ›** at its right, to open **Error Details**. It shows **What failed** (DNS / TCP, proxy, SSH handshake, host key check, authentication, opening the shell, SFTP subsystem, …), the **Target**, the **Proxy**, the **Time** and the **Technical details** (the original error text); **Copy Details** copies it. Passwords, passphrases, private keys, proxy credentials and Authorization headers are removed and the content stays in memory only. When an established session ends midway, the button on the notice of the previous page is called **Error Details**. A connection you canceled yourself has no such button. See [SSH Terminal](SSH-Terminal-EN).

### 18. After `exit` it says "You left the SSH session". Is that an error?

No. Leaving the shell normally (`exit`, `logout`) isn't an error: the terminal page closes and the previous page only says "You left the SSH session" ("You left the SSH session (exit status N)" if the status isn't 0), with no error button. Only when the server drops the connection, the shell is killed by a signal or the transport fails do you see "The SSH session ended…" together with **Error Details**.

### 19. Why is there no pull-to-refresh in the server list, and where is Archive when I swipe?

The server list has no pull-to-refresh: the ledger is on the device, changes show immediately, and the app never probes whether a server is online. Swiping left gives only **SSH** and **Favorites**; **swiping right** gives **Duplicate** (it prefills a new Add Server form from the record, without addresses, dates, notes, payments or SSH settings, and nothing is written until you tap **Save**); **Archive** is in the long-press menu (and in the details' **More Actions**) and always asks for confirmation. See [Servers](Servers-EN).
