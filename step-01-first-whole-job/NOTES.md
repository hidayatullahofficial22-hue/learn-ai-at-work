# Step 01 — Notes

## 1. Model Used

- **Application:** Claude Desktop
- **Model:** Claude Sonnet 5.5
- **Effort level:** Medium
- **Reason for choosing it:** It was available on the free plan.

## 2. ChatGPT Comparison — Planned, Not Tested

I completed the payment-reconciliation job using Claude. I did not repeat the job in ChatGPT.

### Transfer plan

To perform the same job in ChatGPT, I would provide:

**Required source files:**

- `payments-week-44.csv`
- `invoices.csv`
- `customers.csv`
- `credit-and-collections-policy.md`
- Relevant customer emails, after removing confidential information.

**Instructions:**

I would provide ChatGPT with the same whole-job brief used in Claude. It must follow Copperleaf's policies, match payments using the customer name, invoice reference and exact outstanding amount, and never apply an unmatched payment by guesswork.

**Expected deliverables:**

1. `payment-matches.csv`
2. `summary-for-rosa.md`

**Checks:**

I would check the payment count, total amount, unique payment IDs, matched payments, exceptions and policy compliance. I would also independently verify the results against the original files.

**Status:** Planned, not tested. No ChatGPT results are available for comparison.

## 3. What Rosa Must Check Every Monday

Rosa should:

- Confirm that every payment is included and the totals are correct.
- Review every payment marked `needs a person`.
- Verify customer names, invoice references and outstanding balances.
- Investigate partial payments, overpayments, possible duplicates and suspicious transactions.
- Ensure no payment has been applied based on guesswork.
- Personally approve sensitive financial actions according to Copperleaf's policies.

The AI worker can prepare the reconciliation, but Rosa remains responsible for financial decisions and approvals.

## 4. Time Spent

Approximately **6–7 hours**.

## 5. Check Yourself Score

- Score: **6/10**
- Percentage: **60%**
- Only the overall score (6/10) was recorded. Domain-level scores were not retained, so a domain-specific rereading plan could not be prepared.

## 6. My Reflection

1. I learned that AI workers are not limited to personal tasks. We can also use them to perform real business jobs, such as payment reconciliation, data analysis and preparing reports.
2. I learned that we must verify an AI worker's output because AI can make mistakes or misunderstand information. We should check its work instead of blindly trusting it.
3. I learned that AI workers can handle many routine business tasks, allowing humans to focus on supervision, exceptions, important decisions and approvals. Humans remain responsible for the final outcome.
4. I also learned that company policies, data privacy and security rules must be followed when giving AI workers access to business information.

## 7. Important Data-Handling Lesson

During this exercise, I uploaded a customer email containing bank details to Claude. This was not compliant with Copperleaf policy section 10.2, which prohibits uploading bank details to AI tools.

Although the AI did not include those details in its output, the upload itself was still a policy violation.

In future work, confidential information must be removed before uploading files to an AI tool. In a real business environment, such an incident should be reported through the appropriate company procedure.
