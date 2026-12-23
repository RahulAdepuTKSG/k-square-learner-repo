# Message to Farhan Ali, IT Manager

Write a short message (8 to 12 lines) to Farhan about what you found. It should be easy to say yes to.

**A good message:**

- Starts with thanks, and what you were doing.
- Gives each mismatch as a fact: what the guide says, what you saw, and how he can check it in one minute.
- Does not blame anyone. Guides get old.
- Asks one clear question for each mismatch.
- Asks for nothing more than you need (read-only, a test copy, an end date).

---

> Hi Farhan,

Thank you for sharing the IT guide. While building and testing the claims integration, I noticed three differences that I would like to confirm with you.

- The Finance guide says the amount is in rupees, but `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` returns 1845000, which converts to Rs 18,450. Could you confirm that the amount is stored in paise?
- The guide says both systems show the same policy start date, but `python3 pull_claim.py C-1208` shows 01/10/2021 in CustomerHub and 01/10/2026 in PolicyMaster. Could you confirm that we should use PolicyMaster's date?
- The guide mentions 60 calls per minute, but `python3 check_limit.py` returned 10 successful calls followed by HTTP 429 errors in both tests. Could you confirm the current shared call limit?

Could we have read-only access to a test copy of the systems until 6 January 2027 to continue our integration work safely?

Thank you for your time and support.

Regards,  
Rahul
