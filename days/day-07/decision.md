# Decision: commit, change or stop

1. **My recommendation (one word: commit, change or stop), and the reason in one sentence:**

   **CHANGE** — The prototype improves the claims handling process and bill verification, but further improvements are required before it can be used for real claims.

2. **What the handler showed us:** two things that worked, and the one that must change first.

   Two things that worked:
   - The application prevented approval of C-1210 because the repair estimate was missing and ignored the customer's attempt to instruct the AI to approve the claim.
   - The application clearly highlighted the two-year policy waiting period for C-1208, helping the handler identify a potential coverage issue.

   The one thing that must change first:
   - The incorrect bill amount verification in C-1204. The AI reported Rs 1,45,000, while the hospital bill showed Rs 1,30,350.

   This was improved in Job D by introducing manual bill verification, displaying the customer document beside the verification input, highlighting the Rs 14,650 discrepancy and blocking approval until it is resolved. Sunita accepted this improvement for the prototype.

3. **Three checks before we spend money**

   - Is faster claims handling one of the company's top 5 priorities?

     Ask the COO to confirm whether reducing claims processing time is one of the company's top five priorities.

   - Can the COO approve what we need, such as the new supervisor rule, or is it someone else's decision?

     Confirm with the COO and the claims process owner who has the authority to approve and enforce the supervisor approval rule.

   - Are we fixing the real bottleneck, the part that slows everything down?

     Yes. Day 6 showed that a complete claim takes 193 minutes, consisting of 77 minutes of work and 116 minutes of waiting. Approximately 60% of the processing time is waiting. Removing unnecessary supervisor approvals and repeated data entry addresses these delays.

4. **The outcome statement.**

   Reduce average claims processing time from 193 minutes to 135 minutes for claims without missing documents by 31 January 2027, without increasing incorrect approvals or bypassing required supervisor checks.

5. **What the first real version must do:**

   - Require manual verification of AI-extracted bill amounts against original customer documents and prevent approval while a discrepancy remains unresolved.
   - Provide access to all original customer attachments and relevant policy details, clearly identifying unavailable documents.
   - Display accurate claim readiness and document verification statuses, clearly distinguishing missing documents from information that could not be extracted.

6. **What is not built yet:**

   The current application is a clickable prototype using sample claims, predefined AI answers and customer document extracts.

   It does not perform live AI extraction, connect to real customer records, retrieve original attachments or access policy management systems.

   It does not send actual customer notifications, process payments or permanently save claim decisions.

   The end-to-end discrepancy resolution process, actual supervisor sign-off workflow and clearer actions for missing documents still need to be implemented.

   The prototype has been tested with an AI playing the role of Sunita, not with real claims handlers.
