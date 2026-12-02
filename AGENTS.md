# Credit card statement imports

## Expense categories

When an expense's category or parent group is unclear, search the import logs in `output/` across all accounts for an earlier installment of the same purchase or a comparable expense. Use the merchant and description on the `[SUBMIT]` line and confirm the matching `[CREATED]` entry. Reuse the category when the precedent is clear. If the history is missing, conflicting, or leaves the parent group ambiguous, ask the user before generating the batch.

## Charge dates

Use the card statement to identify which purchases and installments belong to each billing period. Keep the charge date when it falls after the previous statement's payment date and on or before the current statement's closing date. If the charge date is on or before the previous payment date, book it on the following calendar day. For example, if the previous statement was paid on November 3, book the October 30 Neuquén installment from the current statement on November 4.

## Payments

Use the payment date and the `Pago Tarjeta` category. Unless the user specifies a time, omit `time` from the TOML so EzUpdater records the local time of each API submission.

## USD charges and payments

Choose one bookkeeping exchange rate per statement, expressed in ARS per USD. A rounded rate based on Galicia's tax-inclusive quote is acceptable. Use that rate for both the peso value of each USD charge and the peso amount credited to the card when the USD payment is recorded. In a cross-currency transfer from a USD account to an ARS card account, `amount` is in USD and `destination_amount` is in ARS. Round peso amounts to cents and record the rate in the transaction comments.
