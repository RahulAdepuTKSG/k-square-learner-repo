# Day 7 field report: would a handler use it?

## 1. Summary for the COO

My recommendation is CHANGE.

The prototype helps claims handlers prioritise claims, review customer documents and follow approval rules.

During testing, the simulated handler, Sunita, identified an incorrect AI-generated bill amount that could lead to an incorrect approval.

I improved the bill verification process by requiring manual verification against the customer document and blocking approval when a discrepancy exists.

Sunita accepted this improvement for the prototype, but access to original documents, accurate claim statuses and a complete discrepancy resolution process are still required before real-world use.

## 2. What we showed

- **Claims Inbox:** Displays claims according to their status and waiting time, helping handlers prioritise their work.
- **AI Summary:** Displays the AI-generated summary, customer document extracts, claim amounts, manual bill verification and important points for the handler.
- **Decision:** Displays available actions based on document completeness, bill verification and supervisor approval rules.

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "It told me a wrong bill amount matched." | Require manual verification against the original bill and prevent approval while an amount discrepancy remains unresolved. | Open C-1204, enter Rs 1,30,350 and verify. The application must display a discrepancy of Rs 14,650 and block approval. |
| "The document box only showed typed extracts of one or two items, with no actual scans or PDFs to inspect." | Provide access to original customer attachments and relevant policy details. Clearly identify unavailable documents. | Open C-1204 and check the customer attachments and policy details. Available original documents must be accessible and unavailable documents must be clearly identified. |
| "'Ready for assessment' and 'Missing documents' contradicted the files." | Clearly distinguish missing documents from information that could not be extracted or verified. | Open C-1207 and C-1208. The inbox and AI Summary must clearly indicate that the bill amount requires manual verification. |
| "'Document received' was the bright purple primary button while 'Ask customer for the missing document' was plain white." | Make requesting the missing document the primary action and require confirmation before marking a document as received. | Open C-1210 and go to the Decision screen. The request for the missing repair estimate must be the primary action. |

## 4. One wrong AI answer

For claim C-1204, belonging to Meena Pillai, the AI incorrectly reported the bill amount as Rs 1,45,000 and indicated that the claimed amount and bill amount matched.

However, the hospital bill extract clearly showed a net payable amount of Rs 1,30,350.

The difference was Rs 14,650.

I improved the prototype by labelling the AI-extracted amount as unverified, adding an empty manual verification input and displaying the customer document beside the verification section.

When the handler entered Rs 1,30,350, the application correctly identified the discrepancy and blocked approval and sending to the supervisor.

Sunita confirmed that this improvement addressed her main concern for the prototype.

The real version must provide access to the original bill, require human verification and provide a complete process for resolving discrepancies before approval.

## 5. The outcome statement

Reduce average claims processing time from 193 minutes to 135 minutes for claims without missing documents by 31 January 2027, without increasing incorrect approvals or bypassing required supervisor checks.

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:**

  The initial application displayed a matching confirmation when the claimed amount and the AI-extracted bill amount were equal, even though the hospital bill showed a different amount.

  I discovered this issue while testing C-1204 with an AI chat playing the role of Sunita.

  I used her feedback to introduce manual bill verification, discrepancy warnings and approval restrictions.

  During further testing, I also found that the customer document was not visible beside the verification input. I corrected the layout so the handler could compare both without repeatedly scrolling up and down.

- **The change request that worked best, word for word:**

  On the AI Summary screen, fix only the layout of the Amount check section and the original customer documents.

  Currently, the original bill is not visible beside the manual verification input. The handler has to scroll down to find the bill.

  Create a two-column layout on desktop:

  - Left column (55% width): Amount claimed, AI-extracted bill amount, manual verification input, Verify amount button and discrepancy warning.
  - Right column (45% width): Original customer documents, including the bill or estimate extract.

  Both columns must start at the same vertical position. Make the document panel independently scrollable if its content is long.

  For C-1204, the original hospital bill showing NET PAYABLE: Rs 1,30,350 must be visible while the handler enters the verified amount.

  On smaller screens, stack the sections vertically.

  Reuse the existing customer documents from the claims data. Do not generate new documents or hardcode bill amounts.

  Do not change the verification logic, Decision screen, approval restrictions, claim data, colours or any other functionality.

  Change only this layout.

---

**Prototype limitations:**

The application uses sample claims, predefined AI answers and customer document extracts.

It does not perform live AI extraction, retrieve actual customer attachments, process real claims, send customer notifications or make payments.

The complete discrepancy resolution process and actual supervisor sign-off workflow are not implemented.

The testing was conducted with an AI playing the role of Sunita, not with a real claims handler.

The proposed processing time of 135 minutes is an estimated business target based on the Day 6 worksheet, not a measured production result.
