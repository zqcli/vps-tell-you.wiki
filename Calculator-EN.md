[中文](Calculator) · **English**

# Remaining Value Calculator

**Purpose**: estimate what the not-yet-used part of a prepaid server is worth at its current renewal price, handy when you negotiate a transfer or just want to know. You can also enter the other party's quote and the transfer fee to get the premium / discount and the estimated amounts for buyer and seller, then copy the result as text or export a **privacy-safe** PNG image.

> The result is **a reference only**: it is not a refund or a sale price, and it doesn't check whether the provider allows transfers. An estimate **never changes any server or payment**.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/calculator.png" alt="Remaining value result" width="260">

## Where to open it

- **Tools** tab › **Remaining Value Calculator**;
- **Costs** tab › **Records & tools** › **Remaining Value Calculator**;
- A prepaid server's details › **Estimate**, or **More Actions › Use for Remaining-Value Estimate** (uses that server's details directly).

## 1. Calculate the remaining value

1. (Optional) Tap **Use a server** and pick a prepaid server. The app only **copies** its current renewal amount, cycle and known service periods and **never changes the server**; editing any input afterwards doesn't write back to the ledger. With no prepaid server you're told you can calculate an independent estimate.
2. Enter the **Renewal price per cycle** (use `0` only for a service known to be free) and the **Original currency** (USD / CNY / EUR).
3. Choose the **Renewal cycle** (every N months).
4. Choose the **Service start date**, the **Valuation date** (defaults to today) and the **Service due date**. **The due date follows "start date + cycle" automatically until you pick a different date yourself.**
5. Tap **Periods and calculation method** to see the formula.
6. Tap **Calculate Remaining Value**.

The **Calculation Result** page shows:

- the **Remaining value** (shown in the original currency, converted with your reference rates when needed);
- the current period's dates and progress (`… to … (end date excluded)`, percent and days remaining), **Remaining service days**, **Daily average for the shown period** and **Renewal price / cycle**;
- "Includes N future periods" when relevant, and "Start dates are inferred from the due date; not proof of payment" when the service start was inferred.

Buttons: **Edit inputs**, **Copy result** and **Preview / Save PNG**.

### How it's calculated

- Remaining value = Σ (renewal price per cycle × fraction of unused days in that cycle). Calendar cycles use actual day counts (not fixed 30-day months), month-ends are anchored from the original due date, and yearly cycles handle leap years.
- The range is `[start, due)`: the start day is included, the end day isn't, and **on the due date the value is 0**.
- A valuation date before a known start date never exceeds that period's full price; whole future periods count at full price; finished periods count 0.
- Without a referenced server it is an "independent estimate": it assumes continuous service until the due date and walks backward until the valuation date is covered, **up to 100 years**; beyond that you're asked to check the dates.
- Metered billing doesn't apply; missing data gives "Unknown", not 0.
- Currency conversion uses your manual reference rates; with none you see "Reference exchange rate missing".

## 2. Transfer quote and fees (optional)

Below the result, **Transfer quote estimate · Optional**:

1. Choose the **Input**: **Enter the quote**, **Enter a premium amount** or **Enter a premium percentage**.
2. For the latter two, choose the **Direction**: **Premium** or **Discount**.
3. Enter **Seller quote · currency**, or **Amount · currency**, or **% of remaining value** (0–1000, up to 2 decimals). A discount can't exceed the remaining value.
4. Enter the **Transfer fee (Push)** and the **Fee currency**.
5. Choose **Who pays the fee**: **Buyer**, **Seller** or **Split equally**. The fee is converted to minor units and then split; **any odd 0.01 goes to the buyer**.
6. Tap **Calculate Quote and Fees** to get the **Settlement**: **Remaining value**, **Discount / Premium**, **Suggested price**, **Buyer / seller fee**, **Estimated buyer outlay** and **Estimated seller net proceeds**.

If a needed exchange rate is missing you'll see "The required exchange rate is missing, so the reference value and settlement amounts can’t be calculated". Add reference rates in [Costs and Payments](Costs-and-Payments-EN) first. **No transaction is ever made here**; check yourself that the provider allows transfers.

## 3. Sharing the result

- **Copy result** copies text with calculation details only (remaining value, valuation date, period, days left, renewal price / daily average, disclaimer). It never includes the server name, address or notes.
- **Preview / Save PNG** shows an image preview (headed "VPS Tell You · Estimate · No ledger entry"). The PNG **contains only amounts, dates, periods and reference rates**: no server name, address, user, account, notes or secrets, and not the optional quote.
  - **Save PNG** saves to Downloads first, then Documents; if the platform provides neither, it saves to the app folder and shows the real path. On a phone the file may sit in the app's private folder, so use Share to save a copy elsewhere.
  - **Share PNG** (iOS / Android) opens the system share sheet. Picking a share option **doesn't prove delivery**; cancel and unknown outcomes are reported honestly and the preview stays.
  - **Generate Again** helps when rendering failed or you want to refresh.

## Tips and limits

- You can **Edit inputs** and recalculate as often as you like; nothing is recorded.
- Amounts are exact to the cent; ratios and rates use exact fractions and the totals are rounded to the cent (midpoints away from zero).
- Fees and quotes are used only for the estimate and aren't saved.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| "Check the dates. Estimates are limited to a 100-year range." | Check start, valuation and due dates |
| "The referenced details have no valid service period" | Fill in the server's dates first, or use an independent estimate |
| "Enter a valid amount" | Use a number with up to two decimals; 0 for free |
| The quote section says a rate is missing | Add the reference rates |
| Saving the PNG failed | Check storage space and permissions; the preview is kept, so you can use Share instead |
