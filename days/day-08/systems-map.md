# Meridian's systems map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** the system answers programs on purpose. It is the owner's promise.
2. **Database copy:** read-only, from a copy of the database, never the live one.
3. **File drop:** the system puts a file in a folder on a schedule.
4. **Screen automation:** a robot clicks the screens like a person. Only if nothing else exists.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---

## ClaimDesk

- **What it holds:** Claim ID, customer ID, policy number, claim type, amount claimed, incident date, received date and claim status.
- **Trusted source for:** Claims and their status.
- **Owner (who says yes to access):** Claims Operations, with technical support from the IT team.
- **How we connect (ladder step and how):** Step 1, official API. We use `GET /claims/{claim_id}` to retrieve claim information in JSON format.
- **How fresh is the data:** The API returns the current stored claim record. Handlers update the claim status manually.
- **Does the IT guide match what you saw?** Yes, for the fields and API we tested. For example, C-1202 returned the status "Documents incomplete".
- **Exit plan:** Inform the handler if the API is unavailable, verify the claim manually in ClaimDesk and contact IT to restore the connection.

## CustomerHub

- **What it holds:** Customer ID, name, city, phone number, customer records and copies of policy information.
- **Trusted source for:** Customer contact details.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Step 1, official API. We use `GET /customers/{customer_id}` to retrieve customer information in JSON format.
- **How fresh is the data:** The API returns the current stored customer record, but copied policy information may be outdated.
- **Does the IT guide match what you saw?** No. The guide says the policy start date always matches PolicyMaster. For C-1208, CustomerHub showed 2021-10-01, while PolicyMaster showed 01/10/2026.
- **Exit plan:** If the API fails, ask Sales and Service to verify customer details manually. Always use PolicyMaster for policy information instead of relying on copied policy dates.

## PolicyMaster

- **What it holds:** Policy number, holder, product, policy status, start date, sum insured, covered members and waiting periods.
- **Trusted source for:** Policies and what they cover.
- **Owner (who says yes to access):** Underwriting. The technical contact is Raghav Iyer.
- **How we connect (ladder step and how):** Step 1, official web service. We use `GET /policy?no={policy_no}` to retrieve policy information in XML format.
- **How fresh is the data:** The service returns the current stored policy record. We have not tested how quickly policy updates become available.
- **Does the IT guide match what you saw?** No. The guide says 60 calls per minute are allowed. In both tests using `python3 check_limit.py`, 10 calls were answered and the next 5 were refused with HTTP 429.
- **Exit plan:** Respect the observed call limit, wait before retrying refused requests and contact Raghav if the service remains unavailable. Use authorised manual verification when necessary. Do not write to PolicyMaster or assume a policy is valid when verification fails.

## Finance file (from FinPay)

- **What it holds:** Policy number, policy year, premium amount, payment date and receipt number.
- **Trusted source for:** Premium payments and money received.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Step 3, file drop. We read the latest CSV file from the `finance-drop` folder because FinPay has no API for other teams.
- **How fresh is the data:** According to the guide, a new file is exported every night at 2 am and contains payments through the previous day. Today's payments appear tomorrow.
- **Does the IT guide match what you saw?** No. The guide says the amount is stored in rupees, but the file stores it in paise. For MM-POL-23310, the raw amount was 1845000, which converts to Rs 18,450.
- **Exit plan:** Check whether the latest file is available and up to date. If it is missing or outdated, ask Finance to provide a new file or confirm the payment manually. Do not assume that a missing payment record means the customer has not paid.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | It is the official claims system where handlers update claim status. |
| Customer's phone | CustomerHub | It is the trusted source for customer contact details. |
| Policy start date | PolicyMaster | It is the original policy system. The copied date in CustomerHub can be incorrect. |
| Premium paid | Finance (FinPay) | It records the money received and provides payment receipts. The amount must be converted from paise to rupees. |