[中文](Costs-and-Payments) · **English**

# Costs and Payments

**Purpose**: the **Costs** tab condenses all your servers' costs into one overview: a monthly cost reference, remaining value, what renews in the next 30 days, breakdowns by provider / group, and a six-month forecast. From here you also set manual exchange rates and browse payment records; in a server's details you record a renewal payment and the due date moves forward automatically.

> Important: **payments are bookkeeping only. The app never pays a provider or anyone else.** Exchange rates are reference values you enter by hand, and remaining value is a reference too, not a refund or a sale price.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/costs.png" alt="Costs overview" width="260"> <img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/renew.gif" alt="Recording a renewal payment" width="260">

## 1. Reading the Costs tab

From top to bottom:

1. **Scope and currency**: the left chip picks the scope (**All groups**, **Ungrouped** or one group); the right chip **Show CNY / USD / EUR** picks the currency for totals. It only changes how totals are converted and shown and **never changes original-currency records**.
2. **Summary card**: **Monthly cost reference**, **Remaining value** and **Renewals in 30 days**; each opens a detail page.
   - Monthly cost reference = unexpired prepaid renewal prices ÷ cycle length in months, plus metered monthly estimates. Services due today or already expired are excluded, and missing dates or costs are marked unknown. It is **not what you paid this month**.
   - The detail pages also show original-currency subtotals and **Conversion coverage x / y** (items that can be converted out of the total; items missing a rate are flagged separately).
3. **Banner**: "N servers with incomplete costs / expired service" and "N amounts have no exchange rate and are left out of totals". Tap to jump to the review page or the rates page.
4. **Expected renewals in the next 30 days**: days `[0, 30)` from today, so the 30th day is not included. It is a forecast at current renewal prices that assumes you keep renewing, and excludes metered bills and expired services.
5. **Monthly cost breakdown**: switch between **By provider** and **By group**; tap a category for its servers. Account-level payments aren't split across groups.
6. **Six months from this month · Prepaid renewals**: a month-by-month forecast; tap a month for its renewal list.
7. **Records & tools**: **Payment Records** (count and total for the last 30 days) and the **Remaining Value Calculator** (see [Calculator](Calculator-EN)).

Two buttons sit in the title bar: **Currencies & Reference Rates** and **Calculation Basis** (explains how each number is computed). "—" means unknown or not applicable, **not free**.

## 2. Currencies and reference rates

Open: **Currencies & Reference Rates** at the top right of the **Costs** tab, or **Settings › Currencies & Reference Rates**.

1. CNY is the base. Enter **1 USD = how many CNY** and **1 EUR = how many CNY** (greater than 0, up to 8 decimals).
2. Leave a field blank if the rate is unknown. A currency without a rate is **left out of totals** and is never treated as 0.
3. Set the **Reference rate date** (no later than today).
4. Tap **Save Reference Rates**.

The app **never fetches live rates**. Changing a rate only affects conversions for display; it **doesn't rewrite** any historical original-currency amount.

## 3. Record a payment / renewal

Requirements: the server is **Prepaid**, has a due date and a renewal cycle, and isn't archived.

1. Open the server's details and tap the `+` on the right of the **Payments** row (or long-press the server in the list and choose **Record Payment**). If it isn't available, tapping explains why (archived, not prepaid, incomplete data, or data still loading).
2. In the **Record a Completed Payment** window:
   - **Amount paid** (prefilled with the renewal amount; `0` means free) and **Payment currency**;
   - **Actual payment date** (defaults to today and **can't be later than today**);
   - **Number of renewal cycles**: **1 cycle**, **2 cycles** or **3 cycles** (each N months), so at most 3 cycles at a time;
   - **New due date**: calculated as the current due date + cycles × renewal cycle, with "Extends from the current due date, …" shown below. It must match the date calculated from the selected cycles;
   - **Note (optional)**.
3. Turn on **I’ve paid the provider and checked the amount paid and new due date.**
4. Tap **Save Payment**. You'll see "Payment recorded. Service periods and totals are updated." and the due date moves forward immediately.

Notes and safeguards:
- The amount paid is **saved separately** and doesn't change the renewal price. Whole cycles only.
- Each submission carries a unique request id, so **tapping twice never records two payments**.
- The payment, the new service periods and the new due date are written in one database transaction: all or nothing.
- This isn't a payment receipt from the provider, and it doesn't change the provider's auto-renewal settings.

## 4. View, edit and delete payments

**Payment Records** page: open it from **Costs › Payment Records** or the **Payments** row in a server's details.

- At the top you can choose the **Payment target** (all payment records or one server), a period (**Last week / Last month / Last 3 months / Last 6 months / Last year / All**) and the **Show deleted** chip.
- **Total recorded payments** counts only valid records; deleted ones are excluded.
- Records of archived servers are marked and read "Server archived · Past payments kept".

Tap a record to open **Payment Details**:

- **Edit** changes only the amount, currency, date and note (bookkeeping details). It **doesn't change service periods, the due date or the number of cycles**, and multi-cycle records can't have their term changed here.
- **Delete Record** is a soft delete: the record stays as **Deleted** (visible with **Show deleted**), no longer counts toward totals, and **the provider doesn't refund anything**. What you can choose depends on whether it is the server's latest renewal:
  - If it is the latest one and the server's term still ends right after it, you're asked to choose **Delete and Roll Due Date Back to …** (the default) or **Delete Record Only, Keep Periods**;
  - Otherwise (a newer renewal exists, or the term has since changed) only **Delete Record Only** is possible; if later renewals exist, the message lists their dates, and you must delete those first to roll the due date back;
  - A rollback restores the due date and the service periods together.

### The orphan-term repair banner

If a payment was deleted but its service periods remain at the end of the server's term (for example you chose "Delete Record Only"), the server's details (and the payment list when filtered to that server) show an amber banner: "The payment for X → Y was deleted. Roll the due date back to X?" Tap it and choose **Roll Back** in the **Roll back the due date?** dialog. The app removes the periods left by that payment and restores the due date, without affecting other payments.

## Tips and limits

- Amounts are whole minor units with up to two decimals; different currencies are never added directly.
- With a missing rate, totals include only what can be converted and show the coverage.
- Metered billing creates no renewal events and can't use "record payment" to renew; maintain the monthly estimate in the server details.
- Older versions may have left "Account bill" history entries. They count once and aren't split across servers; this version can't create new ones.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The `+` is dimmed and tapping shows a reason | Fill in the due date / renewal cycle as told, or restore the archived record first |
| "Must match the date calculated from the selected cycles" | Go back to the automatic value, or change the number of cycles |
| "The payment date can’t be later than today" | Enter the date you actually paid |
| Totals show — or a missing-rate warning | Add the rate in **Currencies & Reference Rates** |
| The due date didn't change after deleting | You chose "Delete Record Only"; use the orphan-term banner to roll back |
