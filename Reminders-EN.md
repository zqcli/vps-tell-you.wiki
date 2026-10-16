[中文](Reminders) · **English**

# Reminders

**Purpose**: set local notifications for each prepaid server, "N days before it expires, at this time", to prompt you to check the bill and decide whether to renew or cancel auto-renewal. Reminders are scheduled entirely on your device and need no network. A notification contains **only the due date and a prompt to check it**, never server names, addresses, accounts or amounts. It doesn't pay anything and doesn't change the provider's renewal settings.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/reminders.png" alt="Notification access and reminder status" width="260">

## 1. Allow notifications first (once)

The app does **not** show a permission prompt at launch; it only asks when you tap the button.

1. Open **Settings › Notification Access** (the value on the right shows the status: Allowed / Not allowed / N scheduled / Unsupported / Not checked / Checking / Check failed).
2. Tap **Allow Notifications** and allow it in the system prompt.
3. Tap **Check Again** and confirm the status becomes "N scheduled".
4. If you denied it before, the system won't ask again: turn notifications on for VPS Tell You in system settings (iOS: Settings › Notifications; Android: App info › Notifications, and keep the "Expiry checks" channel on), then come back and tap **Check Again**.

For a reminder to fire, **both** must be true: system notifications are allowed and reminders are on for that server.

## 2. Set the reminder rule for one server

1. Open the server's details and tap **Reminders & Usage Plan** (the subtitle shows the usage plan and the reminder time, or "Reminders off").
2. On the **Expiry Reminders** page:
   - the switch **Reminders for this server** (reminders only; no automatic renewal or cancellation);
   - **Days before due date**: pick any of **30 days, 14 days, 7 days, 3 days, 1 day, Same day**;
   - **Reminder time**: defaults to 09:00;
   - **My usage plan**: **Keep using** (reminds you to renew before expiry), **Undecided** (reminds you to decide), **Stop using at expiry** (still reminds you to check and cancel auto-renewal). A usage plan is **only a local note**: it doesn't stop provider billing, so cancel renewal with the provider yourself;
   - the preview line says "You’ll be reminded on … (device time zone)", or states clearly that there are no upcoming reminders.
3. Tap **Save**. **Nothing takes effect until you save.** Afterwards you're pointed to **Settings › Notification Access** to check the system status.

Default rule (every new server gets it): on, 7 / 3 / 1 days before, 09:00, usage plan "Keep using".

No reminder is scheduled when: there is no due date, the server isn't prepaid, it's archived, reminders are off, or it's a **demo record**.

Example notification: title "Check VPS expiry", body "A service expires on 2026-11-01. Check the provider’s bill and your usage plan. This reminder doesn’t make payments." (with "Stop using at expiry" it asks you to make sure you've canceled renewal).

## 3. Reminder overview

Once the status is ready, **Settings › Notification Access** shows an overview:

- Metrics: **Scheduled**, **Not covered**, **No reminder**;
- **Upcoming**: the nearest few, grouped as **Today / Tomorrow / Next 7 days / year-month**. **Show All (N)** opens **All Reminders** with **Search by server name** and filters;
- **Servers without reminders**: with the reason (Archived, Demo data, No due date, Not prepaid, Reminders off, Nothing upcoming);
- **Reminder coverage**: explains the limits and delivery caveats.

## 4. Coverage and platform notes

- Only known due dates within the **next 366 days** are scheduled, and reminder times that have already passed are **not retried**.
- **iOS keeps at most the nearest 64 pending reminders, Android 256**; the rest show as "Not covered". **Open the app regularly** so it can schedule more.
- The app rechecks permission and the device time zone each time it comes to the foreground. **After traveling or changing time zone, open the app once**, otherwise reminders already handed to the system may still fire in the old zone. Times skipped by daylight saving move forward and repeated times fire once.
- Android uses **inexact alarms** and doesn't request exact alarms, full-screen notifications or background services, so battery saving, focus modes and vendor restrictions can **delay or block** reminders. "Scheduled" doesn't mean "delivered".
- Android 13 and later needs the notification permission; reminders are restored after a reboot.
- Changing a rule, the due date, a renewal, archiving / restoring, or switching language triggers a recheck and reschedule.
- The Linux desktop build doesn't support scheduled notifications and doesn't pretend to.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Status says "Not allowed" | Turn notifications on in system settings, then tap **Check Again** |
| "0 scheduled" | No server has an upcoming reminder time: check prepaid, due date, off or archived |
| Some servers show "Not covered" | Beyond the 64 / 256 limit or more than 366 days away; opening the app closer to the date schedules them |
| A reminder was late or missing | Check battery saving / focus mode / the notification channel; open the app once after traveling to resync the time zone |
| Demo data has no reminders | Expected: demo records never schedule real notifications |
