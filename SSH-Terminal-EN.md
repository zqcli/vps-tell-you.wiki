[中文](SSH-Terminal) · **English**

# SSH Terminal

**Purpose**: log in to your servers with a full-screen xterm terminal. It supports passwords and SSH private keys (including encrypted keys), host key verification, a special-key row, command snippets, 4 color schemes and smart highlighting. SSH passwords and private keys live only in the device's secure storage and are **never exported**; if a server's host key changes, the connection is **blocked**.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/terminal.png" alt="SSH terminal" width="250"> <img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/terminal.gif" alt="Connecting and switching color schemes" width="250">

> **Safety notes**
> - On the first connection you must **verify the fingerprint independently**; seeing a dialog doesn't make a host trustworthy.
> - If the fingerprint changed, the app stops the connection. There is **no "ignore and continue"**.
> - There is no SSH agent, port forwarding or batch connecting, and no automatic reconnect.
> - After you switch away, the session lasts only as long as the system allows (usually about 30 seconds), then it ends cleanly with a message. For long jobs use `tmux` / `screen` on the server.
> - With a proxy configured, the app **never quietly goes direct**: if the proxy is unavailable, the connection fails.
> - Demo and archived records can't connect.

## 1. Save a login credential

Where: **Settings › Keys & Security**. One credential can be used by several servers.

1. Tap **Add Credential** (the sheet is **Add Login Credential**) and choose a type:
   - **Save username and password**: enter **Credential name**, **Default login username** (optional; only a suggestion for new connections) and **Login password**.
   - **Import SSH key**: enter **Credential name** and **Default username** (optional), then **Choose Private-Key File** (UTF-8, at most 128 KB) or **Paste Complete Private Key** (keeps newlines). Supported: a single OpenSSH / PEM RSA, Ed25519 or ECDSA P-256 / 384 / 521 private key; re-export other formats on your computer first. The key content always stays hidden and the file path isn't saved.
2. **Encrypted private keys**: enter the passphrase in **Private-key passphrase (if any)** (it decrypts the key and is **not the login password**). The passphrase and key format are validated locally at import.
   - By default the passphrase is **not saved**: every connection shows **Unlock SSH Key**; type it and tap **Unlock for This Connection Only**. It's used once and cleared on cancel, a wrong passphrase, timeout, leaving the page or switching targets, and **no network connection is made** in those cases.
   - To save effort you can turn on **Save the private-key passphrase in device secure storage**. It only applies when importing the key; to change it, import the key again.
3. Tap **Save Credential**. The secret then lives only in the device's secure storage; the ledger database stores just metadata and a reference.

Managing credentials: the **Settings › Keys & Security** list is searchable (**Search name or default username**) and filterable. Open **Credential Details**:
- Password: hidden by default. **Verify Device to View Password** (Face ID / fingerprint / device passcode) reveals it for **at most 20 seconds**; it hides immediately when you leave the page or the app goes to the background. On platforms without device authentication (for example Linux) it stays hidden. There is no copy-password or export option.
- Private key: only the public-key fingerprint is shown, and **Copy Public-Key Fingerprint** works; the private key is never displayed.
- **Edit Credential**: leave a field blank to keep the saved secret. Updating a credential only affects future logins and never changes the server's password or `authorized_keys`.
- **Delete Credential**: first review **Impact on current links**, choose **Replace with …** or **Unlink all**, tick the confirmation and tap **Confirm Deletion**. Only the local credential is removed, and it can't be undone.

> Device verification is only a gate for "viewing a saved password". The app itself has **no launch lock**.

## 2. Configure SSH for a server

1. Open the server's details and, under **Connections and controls**, tap **SSH Connection Settings** (subtitle: connection address, port, username and credentials).
2. Fill in:
   - **Host address**: IPv4 / IPv6 / domain, without protocol, port or username. Empty gives "Enter a host address.";
   - **Port**: 1–65535, default 22;
   - **Current connection username**;
   - **Login credential**: opens **Choose Login Credential**; you can **Unlink current credential** or **Keep the settings and choose a credential later**. If the chosen credential's default username differs from the current one, you're asked whether to **Use Default Username** (this server only);
3. Tap **Save SSH Settings**. It only saves the settings and **makes no network connection**; the connection address is stored separately from the ledger address.

If you tap SSH / SFTP without a configuration, the app says "SSH isn’t set up" and offers **Set Up**.

### Connecting through a proxy (SOCKS5 / HTTP / HTTPS)

If your network can't reach the server directly, SSH and SFTP can go out through a proxy. A proxy **only routes the SSH / SFTP / TCP tests you start yourself**; it is not a system proxy.

**1. Save a proxy**: **Settings › Proxies** (in the Security section; subtitle "SOCKS5, HTTP and HTTPS"). Tap `+` at the top right (**Add Proxy**):

| Field | Notes |
| --- | --- |
| **Name** | Required, for example "Office exit" |
| **Type** | **SOCKS5** (default port 1080), **HTTP** (8080) or **HTTPS** (443). When you switch type and the port is still the previous type's default, it changes to the new type's default |
| **Host** | The proxy's IPv4 / IPv6 / domain, without protocol, port or zone |
| **Port** | 1–65535 |
| **Username (optional)** | Fill in if the proxy requires authentication. 1–255 bytes, no control characters; HTTP and HTTPS proxy usernames can't contain a colon |
| **Password** | Required once a username is set. Leave blank to keep the saved password; clearing the username also removes the saved password |

Tap **Save Proxy** ("Proxy saved"). Key points:
- **The password lives only in the device's secure storage.** It isn't in the database, isn't in JSON backups and is never exported. To see a saved password, tap **Verify Device to View Saved Password** (device verification like for login passwords; shown for at most 20 seconds).
- Tap a saved proxy to **Edit Proxy**. **Delete Proxy** asks for confirmation; while any SSH configuration still uses the proxy, the button is dimmed with the message "N servers use this proxy in its SSH settings. Switch to another proxy or Direct before deleting."
- The tag on the right of each list row shows how many servers use it.

**2. Use it in the SSH configuration**: server details › **SSH Connection Settings**, find the **Proxy** section and open **Choose Proxy**: **Direct** (no proxy, the default), a saved proxy, or **New Proxy…**. After saving, the SSH row in the server details shows `user@host:port · via proxy name`. **SSH Quick Connect** has the same **Proxy** row; changes there apply to that one connection only.

**3. The terminal and SFTP share one connection**, so both go through the chosen proxy. Host keys are still checked against the **target** host and port, independent of the proxy.

Behavior and safety:
- **Fail-closed**: if a proxy is configured but was deleted, its password is missing, the proxy can't be reached or authentication fails, the connection fails. It **never falls back to a direct connection**.
- **SOCKS5 resolves the target name at the proxy** (remote DNS): the domain is handed to the proxy as it is, and the device doesn't resolve it. HTTP / HTTPS proxies send `CONNECT host:port` (IPv6 literals in brackets).
- **An HTTPS proxy's TLS certificate is validated normally.** An invalid certificate or failed handshake shows "The proxy’s TLS certificate couldn’t be verified"; verification is never skipped.
- Proxy problems have their own messages, such as "Couldn’t connect to the proxy", "The proxy rejected the username or password", "Connecting through the proxy timed out", "The proxy refused CONNECT (HTTP 403)" and "The proxy can’t reach the target host". For the raw reason see **Error Details** below.

**IPv6**: write the host as `2001:db8::1` or `[2001:db8::1]`; link-local addresses may carry a zone (such as `fe80::1%en0`). It is displayed as `[2001:db8::1]:22` or `user@[2001:db8::1]:22`. Different spellings of one IPv6 address share one host trust record.

## 3. Connect

There are three entry points: **SSH** in a server's details, **SSH** (revealed by swiping a list row to the left) or **Connect with SSH** (long-press menu), and **Tools › SSH Quick Connect**.

1. On the connect page (**SSH Quick Connect**), pick a configured server as **Target server**, or choose **Temporary target · Settings aren’t saved** (then enter **Host address**, **Port**, **Login username** and pick from **Saved Login Credentials**; changes on this page apply to this one connection only).
2. Check **Credential** (**Manage Credentials** and **Edit and Save SSH Settings for This Server** jump to the related pages), **Proxy** (**Direct** or the chosen proxy; you can change it for this one connection) and **Status**: **Host key** shows **Verified** or **Verify on first connect**.
3. Tap **Review and Connect**. The status runs through Connecting → Verifying host identity → Authenticating → Connected · SSH PTY.
4. For an encrypted key without a saved passphrase, **Unlock SSH Key** appears at this point.

## 4. Host keys: first verification and "it changed"

### First connection

**First Connection · Verify Host Identity** shows the host, port, algorithm, the **SHA-256 fingerprint** and the **Full host key**.

1. Check the fingerprint **outside the app**: from the provider console (or ask the administrator), run on the server
   ```sh
   ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```
   and compare the `SHA256:…` output with the one in the dialog (use `ssh_host_rsa_key.pub` etc. for RSA / ECDSA host keys).
2. Only if they match, turn on **I verified the full host identity through an independent source** and tap **Trust and Authenticate**. If they differ, or you're unsure, reject.
3. The host identity must be confirmed **before any authentication data is sent**; your password and key passphrase are never sent to an unconfirmed host.

You can also enter it in advance: **Settings › Keys & Security › Trusted Hosts › Verify Host Key**, paste the public key line from the console (a public key, not a private key and not just a fingerprint), tap **Check Fingerprint**, then **Save Verified Host Trust**. This step **doesn't connect to the server**.

### When the key changed

**Host Key Changed · Authentication Blocked** means the host key for that host and port differs from the one saved earlier. The page shows the **Previous fingerprint** and **Current fingerprint** side by side and says your login credentials haven't been sent.

Possible causes: the server was reinstalled, its OS image replaced, or it was moved to a new host. It could also be a **man-in-the-middle attack**.

1. First tap **Reject Connection** (or just go back).
2. Verify why it changed, and the complete new host key, through an **independent source** such as the provider console.
3. Only if everything checks out, tap **Start Independent Verification**, turn on **I independently verified why it changed and the full new host key**, then tap **Update Trust and Continue Authentication**.
4. If you're not sure, don't connect. There is **no** "ignore and connect" option.

Manage trust under **Settings › Keys & Security › Trusted Hosts**: **Reverify Host** or **Remove Trust** (the next connection must be verified again; servers and credentials aren't deleted). Trust is tied to host address + port + the complete host key and is separate from login credentials. JSON backups **don't** contain host trust.

## 5. Using the terminal

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/terminal.png" alt="Terminal" width="220">

- **Top bar**: target name, connection status and address summary (tap for **Session Details and Help**); three buttons on the right: **Open Keyboard / Hide Keyboard**, **Commands and Snippets** and **Terminal Menu**.
- **Keyboard**: tap the terminal or the keyboard button to type; characters go straight to SSH.
- **Special-key row** (above the keyboard, swipe sideways): **Ctrl** (one-shot, applies to the next key; tap again to cancel), **Esc**, **Tab**, **Ctrl+C**, **Ctrl V** (pastes into the draft, **never sends automatically**), arrow keys, **Enter**, **Home**, **End**.
- **Select and copy**: touch and hold, drag to select, then tap **Copy**. Scroll up for history and tap the down arrow (**Return to Latest Output**). Copying sends nothing over SSH.
- **Font**: bundled DejaVu Sans Mono (licenses are listed in **Session Details**); Chinese uses the device's fallback font.

### Commands and snippets (the draft)

Tap **Commands and Snippets** at the top to open the command panel:

1. **Quick commands**: **Current directory** (`pwd`), **List files** (`ls -lah`), **Uptime** (`uptime`), **Disk usage** (`df -h`), **Memory usage** (`free -h`). Tapping one **only fills the draft; nothing is sent**.
2. **Insert Snippet**: pick one of your command snippets (see below).
3. **Draft to send**: edit it in place; **Paste** reads the system clipboard (more than 16,384 characters is refused).
4. Two buttons at the bottom, with the full target shown:
   - **Send** sends the draft exactly as is, **without adding Enter**;
   - **Send and Execute** sends the same text and then **adds one Enter**.
   - If the text itself contains newlines, carriage returns or control characters, the panel warns that it may run immediately even without Enter. A successful send only means it was written locally, not that the remote command succeeded. If a send can't be confirmed the draft is kept; check the remote state before retrying. **Nothing is resent automatically.**

### Terminal Menu (⋯)

**Session Details and Help**, **Paste into Draft**, **SFTP Files** (opened over the same SSH connection, see [SFTP](SFTP-EN)), **Colors & Highlighting**, **SSH Restart**, **SSH Shutdown** (see Power control below).

### Colors and smart highlighting

**Terminal Menu › Colors & Highlighting**:

- 4 color schemes: **Tokyo Night** (default), **Catppuccin Mocha**, **Dracula**, **GitHub Light**;
- The **Smart highlighting** switch (on by default) colors uncolored output: prompts, IPv4 / IPv6 / MAC, URLs, paths, numbers with units, dates and times, quoted strings, `key=value`, keywords such as error / warn / ok, HTTP status codes, `ls -l` file names and so on. It changes the display only: **nothing sent or received is changed**, selecting and copying are unaffected, ANSI colors printed by the server are kept, and full-screen programs such as vim or top aren't processed.
- Both settings **last only for the current run**; they reset when the app restarts.

### Ending a session

- Close or system back: while connecting it just cancels; once connected you confirm **Disconnect the SSH session?** and tap **Disconnect and Exit** (remote tasks outside tmux / screen may be interrupted, and the unsent draft is discarded).
- Typing `exit` / `logout` to leave normally is **not an error**: the terminal page closes and the previous page only says "You left the SSH session" ("You left the SSH session (exit status N)" when the status isn't 0).
- When the server drops the connection, the shell is killed by a signal or the network breaks, i.e. **you didn't end it**, the terminal page also **closes automatically**; the previous page gives the reason (such as "The SSH session ended. Reconnect to check whether the command finished.") together with an **Error Details** button.
- There is no auto-reconnect and no input replay. To continue, tap connect again; it always opens a fresh session.
- A failure before the session is established (authentication failure, rejected host key, timeout) is explained in a red banner at the top of the connect page so you can fix it and retry.

### What happens when you switch to the background

- Switching to another app or the Home Screen does **not** disconnect right away. iOS asks the system for a short stretch of background time (the system decides the length, usually about 30 seconds); Android keeps the session for a fixed 30 seconds.
- If you come back within that time, the terminal **simply continues**.
- After that the session ends cleanly with the message "SSH session to … ended because the app stayed in the background", and the terminal page closes. Nothing reconnects and no input is replayed.
- This is best effort: Android has no foreground service, so once the system freezes the process no TCP session can survive, and on iOS the duration is entirely up to the system.
- **Put long jobs in `tmux` / `screen`.** They keep running on the server after a disconnect; reconnect and `tmux attach` when you're back.

### Error Details

When a connection fails you can see more than a short message, namely which step it failed at:

1. Tap the red banner, or the **Details ›** at its right end (when a session ended midway, the button on the notice of the previous page is **Error Details**), to open **Error Details**.
2. The sheet lists **What failed** (for example "DNS / TCP connect", "Proxy", "TLS to the proxy", "SSH handshake", "Host key check", "Authentication", "Opening the shell", "SFTP subsystem", "During the session"), the **Target** (`user@host:port`), the **Proxy** (when one was used), the **Time**, and the **Technical details** (the original error text, such as SocketException, SSHAuthFailError, a SOCKS5 reply code or an HTTP status line).
3. **Copy Details** copies everything, handy for an issue or for your provider.

Privacy: passwords, passphrases, private keys, proxy credentials and Authorization headers are removed before anything is shown or copied. The content **exists only in memory** and is never written to the database, logs or backups. A connection you canceled yourself shows no such button. Before pasting into a public issue, read it once more and wipe any IP you don't want public.

## 6. Command snippets

Where: **Tools › Command Snippets**.

1. Tap `+` **Add Snippet** and fill in **Snippet name** (1–80 characters) and **Full content (preserves original newlines and control characters)** (up to 16,384 characters).
2. Content is **stored as plain text; never put passwords, keys or tokens in it**. Snippets aren't part of JSON backups.
3. Tap a snippet to **Preview and Insert into Draft**: the preview shows an escaped form (newline `\n`, carriage return `\r`, tab `\t`), and **neither previewing nor inserting sends anything**. You can also edit or delete it.

## 7. Power control

**Tools › Power Control**, or **SSH Restart** / **SSH Shutdown** in the terminal menu.

- It runs a fixed command over the current SSH connection (`sudo -n shutdown -r now` / `sudo -n shutdown -h now`), so the server must grant the permission;
- It needs **two confirmations**: first "Review Target", then you type the full `username@host:port` and tap the **Once** button; at most one dispatch per session;
- **A shutdown can't be undone over SSH**; power on from the provider's panel. Restarting or shutting down **doesn't stop provider billing**;
- After a disconnect or timeout the result is **unknown**; check the provider console. It is never resent automatically.

## Tips and limits

- Most SSH failures come from the wrong port, username or credential. Errors are short localized messages such as "Check the SSH port, username, and credentials"; the server's raw text isn't shown.
- To protect input and the recent-apps preview, the Android build blocks screenshots of the app window (FLAG_SECURE), so system screenshots may be black.
- Keyboard layouts, rotation and network switching still behave differently per phone; please try them on your own device.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| "SSH authentication failed. Check the username and credentials." | Check **Current connection username** and the credential; does the server allow passwords / this key? |
| "SSH TCP connection timed out" / "SSH handshake timed out" | Use the [TCP Test](TCP-Test-EN) to see whether the port is reachable; check firewalls and the address |
| "This private key needs a passphrase. Reconnect and enter it." | The key is encrypted: enter the passphrase when connecting, or choose to save it when importing |
| "The private key doesn’t match the saved public-key details" | Import the matching private key again |
| "Host Key Changed" appears | See section 4. Don't blindly update trust; also see the [FAQ](FAQ-EN) |
| Tapping SSH shows a demo / archived notice | Demo and archived records can't connect |
| The terminal closed after I was away for a while | The session ends after the time the system allows in the background (about 30 seconds) with "SSH session to … ended because the app stayed in the background"; use `tmux` / `screen` for long jobs |
| "Couldn’t connect to the proxy" / "Connecting through the proxy timed out" | Check host, port and type under **Settings › Proxies**; test the proxy itself with the **Proxy** row of the [TCP Test](TCP-Test-EN) |
| "The proxy rejected the username or password" / "The proxy requires a username and password" | Edit the proxy and enter the username and password again |
| "The proxy’s TLS certificate couldn’t be verified" | The HTTPS proxy's certificate is invalid or untrusted; use a trusted certificate, or a SOCKS5 / HTTP proxy |
| "The selected proxy no longer exists. Choose another." | Pick another proxy or **Direct** in the SSH settings; the app never switches to direct by itself |
| The short error message isn't enough | Tap **Details ›** to open **Error Details**, read the failing step and the original error, and use **Copy Details** if needed |
| "You left the SSH session" after `exit` | Normal exit, not an error |
