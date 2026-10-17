[中文](Security-and-Privacy) · **English**

# Security and Privacy

**Purpose**: explain what VPS Tell You keeps where, when it goes online, which system permissions it asks for, and what it deliberately does **not** do. Every statement matches the actual behavior in the source code; abilities that haven't been verified on real phones are called out as such.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/about.png" alt="About page" width="250">

## 1. Local-first, no account, no telemetry

- The ledger is stored in a SQLite database on the device (`ledger.sqlite3` in the app-support folder). **No account, no cloud sync, no ads, no telemetry or analytics.**
- The ledger starts empty and holds only what you enter by hand.
- If the database can't be opened, the app **never deletes and recreates it**. It shows "Couldn’t open the local ledger", your data is still there, and **Try Again** is offered. A database written by a newer version is never destructively downgraded by an older one.
- **Don't clear app data or reinstall to "fix" something.** That deletes the ledger and the saved credentials.

## 2. Credentials and secrets

- Login passwords, SSH private keys, key passphrases and **proxy passwords** live only in system secure storage: the Keychain on iOS (available while unlocked, **this device only**, not synced to iCloud) and Keystore-backed secure storage on Android. SQLite holds only metadata such as the credential name and default username, plus opaque references.
- When secure storage is unavailable, operations **fail with a clear error and never fall back to plain text**.
- Secrets are **not** written to the ledger database, JSON backups or logs, and there is no way to copy or export a secret. The private key details show only the public-key fingerprint.
- **Device verification (biometrics)** is used **only to reveal a saved login password or proxy password**. After success it shows for at most 20 seconds and hides immediately when you leave the page or the app goes to the background; without device authentication it stays hidden, and Linux can't reveal it. It is an app-level display gate and doesn't mean each secret is encrypted by biometric hardware.
- **There is no app lock**: opening the app doesn't ask for Face ID or a passcode, and there's no "lock on launch" setting. If you need that, rely on your phone's lock screen and any system-level app lock.
- A temporary proxy (**Enter Proxy…** in the TCP Test) isn't saved, and its password isn't stored either.
- An encrypted key's passphrase isn't saved by default and is entered for each connection; it's saved only if you explicitly turn on **Save the private-key passphrase in device secure storage**.
- The Android build blocks screenshots of the app window (FLAG_SECURE) and disables system cloud backup and device-to-device transfer.
- Notes (server notes, payment notes) and command snippets are **not encrypted**; don't keep secrets in them.
- Still not fully verified on real phones: Keystore / Keychain and screen-lock behavior, Face ID / PIN flows, and the many keyboard and background behaviors. Test on your own device.

## 3. Host keys and SSH

- The first connection requires you to verify the complete host key fingerprint independently, and **no authentication data is sent** before you confirm.
- A changed host key **blocks authentication**; the only way forward is the "independent reverification" flow, and there is no "ignore and connect".
- There is no SSH agent, port forwarding, auto-reconnect or batch connecting; SFTP handles files only.
- A **proxy** (**Settings › Proxies**; SOCKS5 / HTTP / HTTPS) only routes the SSH / SFTP / TCP tests you start yourself and is not a system proxy. With a proxy configured the app never falls back to a direct connection (fail-closed); SOCKS5 resolves domain names at the proxy and an HTTPS proxy's TLS certificate is validated normally. When you connect through a proxy, its operator can see which target address you connect to and when (SSH content stays encrypted by SSH), so use only proxies you trust.
- Proxy details (name, host, port, username) and passwords are **not part of JSON backups**.
- After the app goes to the background, a session lasts only as long as the system allows (usually about 30 seconds) and then disconnects cleanly, with no automatic reconnect.
- **Error Details** for a failed connection exist only in memory; passwords, passphrases, private keys, proxy credentials and Authorization headers are removed first, and nothing is written to the database, logs or backups.
- See [SSH Terminal](SSH-Terminal-EN).

## 4. Network access list

The app requests Android's `INTERNET` permission, and its real network behavior is **only** the two kinds below, with no third kind:

| # | Triggered by | Where to | Content |
| --- | --- | --- | --- |
| 1 | Your own action | The servers you entered (via the proxy you entered, if one is configured): **SSH / SFTP / TCP test** | Exactly the data those features need |
| 2 | App launch (can be turned off), **Check for Updates**, pull to refresh on **All Providers** | The repository's `catalog/` on `raw.githubusercontent.com` and `cdn.jsdelivr.net` (mirror) | Read-only HTTPS GET of `index.json` and logo images. **No** account, device or ledger identifiers, no query parameters, and no ledger, server, credential or provider-list data is uploaded |

Notes:
- GitHub / jsDelivr, as ordinary web servers, see your IP address, the request time and the system default User-Agent, the same as for any public web page.
- **Update on Launch** is on by default and only fires if the last successful check was at least 12 hours ago. You can turn it off under **Settings › Providers › Provider Directory**; then the app goes online only when you check manually.
- Directory content is parsed strictly and logos are verified with SHA-256. The app executes no code from the directory and **never opens URLs** (websites can only be copied; nothing jumps to a browser).
- Exchange rates are entered by you and **never fetched**.
- Expiry reminders are **local notifications** and don't go through any push server.
- No crash reporting, no analytics SDKs, no third-party ads.

## 5. System permissions

| Platform | Permission | When it's used |
| --- | --- | --- |
| Android | `INTERNET` | The network access above |
| Android | `POST_NOTIFICATIONS` | Local expiry reminders (Android 13+; requested only when you tap **Allow Notifications**) |
| Android | `RECEIVE_BOOT_COMPLETED` | Restoring scheduled reminders after a reboot |
| Android | `USE_BIOMETRIC` | Device verification when viewing a saved password |
| iOS | Notifications | Same as above; requested only when you tap the button |
| iOS | Face ID | Device verification when viewing a saved password (with Chinese and English usage text) |

The app does **not** ask for camera, location, contacts, microphone or photos. Upload and restore use the system file picker so you choose the files yourself. iOS file sharing is on, but only files you export / download (such as SFTP Downloads) appear in the Files app; the ledger database is in a hidden folder.

## 6. Safety meaning of backups and exports

- A JSON backup is plain text and **contains no** credentials, SSH settings or host trust; see [Backup and Restore](Backup-and-Restore-EN).
- Reminder notifications contain only the due date and a prompt to check; no server name, address, account or amount.
- The calculator's PNG contains only amounts, dates, periods and reference rates; no name, address or notes.
- Remaining value and exchange rates are for reference; "archive" doesn't cancel a service; "payment" is bookkeeping only.

## 7. Reporting a security problem

Please use [Issues](https://github.com/zqcli/vps-tell-you/issues) and **don't** paste passwords, private keys, real IP addresses or backup files into a public issue. For a vulnerability that needs private discussion, first open an issue that says only "I have a security issue", with no details.

Source and license: [MIT](https://github.com/zqcli/vps-tell-you/blob/dev/LICENSE). The licenses of third-party components can be read under **Settings › About › Open-Source Components**.
