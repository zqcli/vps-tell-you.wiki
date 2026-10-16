[中文](Home) · **English**

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/hero.png" alt="VPS Tell You" width="720">

# VPS Tell You User Guide

**VPS Tell You** is a local-first ledger for your personal VPS servers (Flutter; iOS and Android share one interface). It keeps track of every server's due date, cost and connection details: expiry reminders, a cost overview, a remaining-value calculator, plus an SSH terminal, SFTP file manager and TCP check, all on your phone.

- Current version: **0.5.0** (source release; there are no prebuilt binaries yet, see [Install](Install-EN))
- Free, MIT-licensed open source, supported only by voluntary donations. No ads, no account, no telemetry
- Your data stays on the device. The only thing the app downloads on its own is the public Provider Directory, see [Security and Privacy](Security-and-Privacy-EN)

> **Five safety meanings to remember**
> 1. **Archiving** only hides a record on this device. It **doesn't cancel the service or stop provider billing**.
> 2. **Payments** are bookkeeping only. The app **never pays anyone**.
> 3. SSH passwords and private keys live only in the device's secure storage and are **never exported**. A changed host key **blocks** the connection.
> 4. JSON backups are **not encrypted** and contain **no credentials**.
> 5. Remaining value and exchange rates are for reference only, not a refund or a sale price.

## Feature map

| I want to… | Go to |
| --- | --- |
| Build the app onto my phone, re-sign after 7 days | [Install](Install-EN) |
| Record my first server in two minutes | [Quick Start](Quick-Start-EN) |
| Add / edit servers, groups, favorites, search, filters, archive | [Servers](Servers-EN) |
| Pick a provider, see logos and descriptions, update the directory, propose a provider | [Providers](Providers-EN) |
| See the cost overview, set exchange rates, record payments and renewals, delete a payment | [Costs and Payments](Costs-and-Payments-EN) |
| Estimate a transfer price, export a privacy-safe PNG | [Calculator](Calculator-EN) |
| Set expiry reminders, check notification permission | [Reminders](Reminders-EN) |
| Log in over SSH, save a password or key, verify host keys, use snippets | [SSH Terminal](SSH-Terminal-EN) |
| Browse / upload / download / edit files on a server | [SFTP](SFTP-EN) |
| Check whether a host and port is reachable | [TCP Test](TCP-Test-EN) |
| Export a JSON backup, move to a new phone | [Backup and Restore](Backup-and-Restore-EN) |
| Learn where data lives, what goes over the network, which permissions are used | [Security and Privacy](Security-and-Privacy-EN) |
| Something went wrong | [FAQ](FAQ-EN) |
| Contribute code or a provider | [Contributing](Contributing-EN) |

The app has four tabs at the bottom: **Servers**, **Costs**, **Tools** and **Settings**.

- **Servers**: the ledger list. The top right has Providers and Add Server.
- **Costs**: cost overview, payment records, the Remaining Value Calculator, Currencies & Reference Rates.
- **Tools**: Remaining Value Calculator, SSH Quick Connect, TCP Connection Test, Command Snippets, Power Control.
- **Settings**: Manage Groups, Archived Records, Providers, Keys & Security, Currencies & Reference Rates, Notification Access, Appearance, Language, Ledger Backup & Restore, About.

## Project links

- Source and overview: [README](https://github.com/zqcli/vps-tell-you/blob/dev/README.md)
- Release notes: [CHANGELOG (中文)](https://github.com/zqcli/vps-tell-you/blob/dev/CHANGELOG.md) · [CHANGELOG (English)](https://github.com/zqcli/vps-tell-you/blob/dev/CHANGELOG.en.md)
- Bug reports and ideas: [Issues](https://github.com/zqcli/vps-tell-you/issues)
- License: [MIT](https://github.com/zqcli/vps-tell-you/blob/dev/LICENSE)

When you report a problem, **don't** paste passwords, private keys, real IP addresses or backup contents.

## What the app does not have

To avoid confusion: there is **no** account system, cloud sync, provider panel / API import (the SolusVM and RackNerd adapters were removed) or plan catalog, and **no** app lock (opening the app needs no Face ID or passcode; device verification is only used to reveal a saved login password).
