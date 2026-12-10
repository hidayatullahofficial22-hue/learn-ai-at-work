# My Independent Checks — Step 01

## Purpose

I independently checked five problematic payments identified by Claude against the original Copperleaf payment and invoice files.

My goal was to verify whether Claude's findings were supported by the original records.

## 1. PAY-9035 — Partial Payment

- Customer: Bluebell Tea House
- Invoice: INV-4247
- Invoice status: Open
- Invoice amount: $100.99
- Payment received: $50.49
- Remaining balance: $50.50

**My finding:** Claude was correct. The customer paid only part of the outstanding invoice amount. This payment needs human investigation.

## 2. PAY-9036 — Overpayment

- Customer: Station Square Kiosks
- Invoice: INV-4242
- Invoice status: Open
- Invoice amount: $281.05
- Payment received: $401.05
- Excess amount: $120.00

**My finding:** Claude was correct. The payment exceeds the invoice amount by $120.00. Rosa must investigate the extra amount.

## 3. PAY-9039 — Possible Duplicate

- Customer: Sunny Side Diner
- Invoice: INV-4215
- Payment: $792.45
- Compared with: PAY-9001
- Both payments have the same customer, invoice reference and amount.
- Both payment records are present in payments-week-44.csv.
- Original invoice status: Open.

**My finding:** Claude correctly identified a possible duplicate. Rosa must investigate whether both payments were received and whether one is a duplicate. The original invoice file alone does not establish how the payments were subsequently applied.

## 4. PAY-9040 — Already-Paid Invoice

- Customer: Quarry Lane Café
- Invoice: INV-4122
- Invoice status: Paid
- Amount already paid: $152.91
- New payment received: $152.91

**My finding:** Claude was correct. The invoice was already fully paid in the original records. Rosa must investigate the additional payment before deciding what to do with it.

## 5. PAY-9042 — Invalid Invoice Reference

- Customer: Little Fern Café
- Payment received: $212.40
- Invoice reference: INV-9999
- Invoice found in invoices.csv: No

**My finding:** Claude was correct. The referenced invoice does not exist in the invoice file. Rosa must investigate which invoice, if any, this payment belongs to.

## Overall Conclusion

I independently checked all five problematic payments against the original company records.

Claude's five findings were supported by the records I inspected.

All five payments require human investigation rather than automatic matching.

I learned that AI can perform repetitive business tasks, but its work must be checked against original evidence. Financial decisions and uncertain payment allocations must remain with an authorized human.



## 6. Full-Job Verification — 42 Payments

I checked Claude's two deliverables against the original payment, invoice and customer records.

### Reconciliation results

- Total payment records: 42
- Total payment amount: $31,367.91
- Matched payments: 34
- Payments needing a person: 8
- Matched amount: $25,784.54
- Unmatched amount: $5,583.37

### Checks performed

- Confirmed that the CSV contains 42 rows and 42 unique payment IDs.
- Confirmed that every payment from the original payment file appears exactly once.
- Confirmed that the CSV total agrees with the original payment total.
- Checked all 34 matched payments against the customer, invoice reference, invoice status and outstanding amount.
- Confirmed that all eight exceptions have an amount_applied value of zero.
- Confirmed that the summary totals agree with the CSV totals.
- Reviewed the eight exception explanations and relevant policy references.

### Data-handling lesson

During this exercise, I identified a data-handling issue: the Station Square customer email contained bank details that were uploaded to Claude. Although Claude excluded those details from its output, policy 10.2 says bank details must never be uploaded to an AI tool.

In future workflows, confidential bank details must be removed before sharing customer emails with AI.

### Overall finding

The 42-payment reconciliation and summary passed my checks. No payment was automatically applied when it needed human investigation.

The data-handling issue remains an important compliance lesson.
