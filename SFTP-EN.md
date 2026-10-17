[中文](SFTP) · **English**

# SFTP

**Purpose**: browse a server's folders on your phone, upload, download, create, rename / move and delete items, and edit config files in the built-in text editor (line numbers, syntax highlighting). It reuses your SSH credentials and host key verification, handles files only, **runs no remote commands** and does no port forwarding.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/sftp.png" alt="SFTP browser" width="250"> <img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/sftp-editor.png" alt="SFTP text editor" width="250">

> **Heads-up**: deleting is **permanent on the server** and there is no recycle bin. What you can touch depends entirely on the SSH account's permissions (or chroot); the app doesn't restrict it for you.

## 1. Open SFTP

There are two entry points, and both lead to the same file browser:

1. **From a server's details**: **Connections and controls › SFTP Files**. "Connecting SFTP…" appears first (cancellable) and goes through the same host key verification dialog as SSH (plus the passphrase dialog for encrypted keys); **no authentication data is sent before verification**. On success the browser opens, and **closing that page closes the connection**.
   - Archived / demo records are dimmed with a reason; without an SSH setup you're led to **SSH Settings**; with a missing credential you see "Choose a credential in the SSH settings first."
2. **From the terminal**: in a connected terminal, **⋯ menu › SFTP Files**. It opens an SFTP channel on the **same SSH session** in a large sheet: no reconnect, no re-authentication, nothing written to the shell, and your command draft stays as it is. Closing the sheet closes only SFTP; when the terminal session ends the sheet closes with it.

**When you switch to the background**: the session isn't dropped right away. It is kept for a short time the system allows (iOS asks the system, usually about 30 seconds; Android a fixed 30 seconds), transfers in progress carry on, and when you come back it simply continues. After that the page closes and the session ends cleanly with "SFTP session to … ended because the app stayed in the background"; **transfers still running are canceled** and half-written local / remote temporary files are cleaned up. A system file picker or share sheet that pushes the app to the background doesn't count as leaving. For big files keep the app in the foreground, or use `tmux` / `screen` in the terminal with a tool such as `rsync`. An SFTP sheet opened from the terminal follows the terminal session, and the terminal page decides whether to keep or end it.

If the server's SSH settings use a **Proxy**, SFTP connects through that proxy too (see [SSH Terminal](SSH-Terminal-EN)).

## 2. Browse

- You start in the account's home folder. The title is the current folder name (**Root** for `/`); under it is a **path breadcrumb** where you can tap any level and scroll sideways. Tap **Parent folder** to go up.
- Folders come first. **More** at the top right offers **Sort by** (**Name / Size / Modified**) and **Show hidden files** (off by default). **Search folder** filters the current folder; beyond 200 items it pages, with **Show More (N)**; pull down to refresh.
- Each row shows an icon (folder / file / link), the name, size, modified time and the permission string.
- **Tap a folder** to enter it; **tap a file** (or long-press) for a menu: **View / Edit** (text, ≤ 512 KiB), **Download**, **Rename / Move**, **Copy Path**, **Delete**. **Swipe left** on a row to reveal rename and delete.
- An empty folder reads "This folder is empty". After the connection drops the page says "The SFTP connection ended" and you can only close it and reopen.

## 3. Create, rename, delete

Tap **New** (`+`) at the top right: **New Folder**, **New Empty File**, **Upload from Phone**.

- **New Folder / New Empty File**: enter a name and tap **Create**. A name can't be empty or contain `/`; an existing name gives an error and **is never overwritten**.
- **Rename / Move**: the **Rename or Move** dialog has **Name** and **Folder**. Change the name to rename; change the folder (an absolute path starting with `/`) to move. An existing target gives an error and isn't overwritten.
- **Delete**: first confirm that it's "deleted permanently on the server".
  - Files and links are deleted directly (for a link, only the link is removed; it isn't followed).
  - An empty folder is deleted directly; a **non-empty folder** gets a second confirmation, **Delete folder and everything in it?**, and only **Delete Everything** deletes recursively. A folder with **more than 2,000 items** is refused as a whole and nothing is deleted.
  - Recursive delete also refuses `/`, `.` and `..`.

## 4. Upload and download

- **Upload**: **New › Upload from Phone**, choose one or more files in the system file picker (the Files app on iOS); they join the upload queue ("N uploads queued"). If a file with the same name exists you're asked to **Overwrite** or skip. Uploads are written to a temporary `.name.random.part` file and renamed when complete, so a failure never leaves a half-written target; if the connection drops abruptly, the temporary file may remain on the server.
- **Download**: **Download** in the file menu. Files are saved in the app folder **SFTP Downloads** (a numbered name is used instead of overwriting), and you get the save location plus a **Share** button (system share sheet; on iOS you can "Save to Files").
  - iOS: visible in the Files app under On My iPhone › VPS Tell You › SFTP Downloads;
  - Android: files are in the app's private folder, so use **Share** to save a copy elsewhere.
- **Large files**: uploads / downloads over 100 MB first ask for confirmation in **Large File**, so time and data use don't get out of hand.
- **Transfer queue**: the progress bar at the bottom shows "Uploading / Downloading …" and "i of n"; opening it shows **Transfers**. They run one at a time, each can be canceled, and there are **Cancel All** and **Clear Finished**. Canceling or failing cleans up partial files. Closing the page during a transfer asks first (**Cancel Transfers and Close**).

## 5. The text editor

Open it with **View / Edit**.

- **UTF-8 monospace editing** with **line numbers** on the left; long lines scroll sideways. The top shows the file size and "UTF-8".
- The **Open Keyboard / Hide Keyboard** button controls the soft keyboard, handy for just reading a long file.
- **Syntax Highlighting** (toolbar menu): **Auto-detect** (by file name, extension, shebang), **Off (plain text)**, **Generic**, or pick a language: Shell, YAML, JSON, INI / conf, nginx, Dockerfile, Python, JS / TS, Markdown, XML / HTML, SQL. Colors follow the terminal color scheme and adapt to light / dark mode. **Files over 256 KiB aren't highlighted.**
- **Opening limit 512 KiB**; larger files say "Too large to open as text". A binary or non-UTF-8 file says "Not a UTF-8 text file" and isn't opened.
- **Save**: before saving, the app compares the file's size and modified time on the server. If it changed after you opened it, **File Changed on the Server** asks whether to **Overwrite**. Saving goes through a temporary file and a rename, and keeps the original permission bits where possible.
- Closing with unsaved edits asks **Discard unsaved changes?**.

## Limits and tips

- You can only act within your account's permissions; otherwise you see "Permission denied"; a missing item says "Not found. It may have been moved or deleted."
- Some servers disable SFTP for the account: after about 15 seconds you get "The server didn’t open SFTP. It may be turned off for this account." or "SFTP isn’t available on this connection".
- There is a tiny race between rename's "target doesn't exist" check and the actual rename (OpenSSH's posix-rename replaces the target).
- Android's file picker reads the whole chosen file into memory, so picking a huge file risks running out of memory.
- Raw server error text isn't shown, and file contents aren't logged.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| "Connecting SFTP…" then a failure | First make sure the [SSH Terminal](SSH-Terminal-EN) can log in; the server may have SFTP disabled |
| "Host Key Changed" appears | Follow section 4 of [SSH Terminal](SSH-Terminal-EN); don't blindly update trust |
| Upload says the file already exists | Choose **Overwrite** or skip |
| Can't find a downloaded file | iOS: the Files app. Android: use **Share** to save it elsewhere |
| The editor won't open | The file is too large (>512 KiB) or not UTF-8 text; download it and handle it on a computer |
| "Couldn’t open SFTP" and the reason isn't clear | Tap **Details ›** next to the error to open **Error Details** (the failing step may be "SFTP subsystem", the proxy, the host key check and so on) and use **Copy Details** if needed; see [SSH Terminal](SSH-Terminal-EN) |
| The SFTP page closed after I was away and the transfers were canceled | The session ended after the time the system allows in the background (about 30 seconds); reopen it and transfer again |
