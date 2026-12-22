# Feedback log: what the handler taught us

One row for each stop, surprise or correction. Write it in the handler's own words first, then turn it into a rule.

**Handler played by:** An AI chat, using the handler card.

**Version tested:** My own Google AI Studio prototype.

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| 1 | C-1204, AI Summary | "It told me a wrong bill amount matched." | The bill amount must be independently verified against the original document before showing that the amounts match or allowing approval. | Open C-1204. Verify the original bill amount of Rs 1,30,350 against Rs 1,45,000. Show a mismatch of Rs 14,650 and prevent approval while the discrepancy is unresolved. |
| 2 | C-1204, C-1210, C-1208, AI Summary | "The document box only showed typed extracts of one or two items, with no actual scans or PDFs to inspect." | The real version must provide access to original customer attachments and clearly identify unavailable documents. | Open C-1204. Check the attachment list. Available original documents must be accessible, and unavailable documents must be clearly labelled. |
| 3 | C-1207 and C-1208, Inbox and AI Summary | "'Ready for assessment' and 'Missing documents' contradicted the files." | When a bill amount cannot be verified, show a clear verification warning even if the claim is ready for assessment. Distinguish missing documents from unavailable document text. | Open C-1208. The inbox and AI Summary must clearly show that the bill amount is not found and requires manual verification. |
| 4 | C-1210, Decision | "'Document received' was the bright purple primary button while 'Ask customer for the missing document' was plain white." | When a required document is missing, requesting the document must be the primary action. Document received must require confirmation. | Open C-1210 and go to Decision. Ask customer for the missing document must be the primary action. Document received must ask for confirmation before changing the status. |

**The wrong AI answer she found, and what the real version will do about it:**

For claim C-1204, the AI incorrectly reported the bill amount as Rs 1,45,000 and indicated that both amounts matched. However, the original hospital bill clearly shows a net payable amount of Rs 1,30,350.

The difference is Rs 14,650.

The real version must require independent verification against the original bill, clearly display any discrepancy, and prevent approval until the discrepancy is resolved.

**The one change I made (Job D), and the result of my test case:**

Based on Sunita's feedback, I improved the bill amount verification feature on the AI Summary screen.

The AI-extracted bill amount is now labelled as unverified, and the manual verification input starts empty. The customer document extract is displayed beside the verification section so the handler can compare the amounts directly.

I tested C-1204 using the original hospital bill amount of Rs 1,30,350. The application correctly identified a discrepancy of Rs 14,650 against the claimed amount and the AI-extracted amount of Rs 1,45,000.

The application prevents approval before manual verification and while a discrepancy remains unresolved. It also displays the supervisor approval requirement for claims above Rs 1,00,000.

The Decision screen displays an Approval blocked warning and provides a Review bill discrepancy button.

After retesting, Sunita confirmed that her main concern about the bill amount check had been addressed for this prototype.

Test result: Passed for bill verification and discrepancy detection.

Remaining requirements for the real version:

- Access to all original customer attachments and policy details.
- Accurate claim readiness and document verification statuses.
- Clearer primary actions when required documents are missing.
- An end-to-end discrepancy resolution process and supervisor approval workflow.