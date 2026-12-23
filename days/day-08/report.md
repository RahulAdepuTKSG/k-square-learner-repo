# Day 8 field report: Meridian's systems

## 1. Summary for the COO

We successfully retrieved claim, customer, policy and payment information from Meridian's four systems into one view.
Our tests found three differences between the IT guide and the actual systems.
These differences could lead to incorrect payment information, incorrect claim decisions and delays in processing claims.
The most important lesson is that we must verify information against its trusted source before using it to make decisions.
Before building the real application, we should confirm these findings with IT and ensure that our application does not disrupt existing operations.

## 2. The four systems, in one line each

- **ClaimDesk:** Stores claim details, claimed amounts, incident dates, received dates and claim status.
- **CustomerHub:** Stores customer contact details and copies of policy information.
- **PolicyMaster:** Stores official policy details, including policy status, start dates, insurance cover, covered members and waiting periods.
- **Finance (FinPay):** Records premium payments and provides a payment file every night.

Source: IT guide and the results of `python3 pull_claim.py C-1204`.

## 3. The three mismatches, and why they matter for claims

### Mismatch 1: Premium amount

The IT guide says premium amounts are stored in rupees, but the Finance file stores them in paise.

I ran `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` and found the amount 1845000. After dividing by 100, the correct premium is Rs 18,450, as shown by `python3 pull_claim.py C-1204`.

Trusting the guide would display Rs 18,45,000 instead of Rs 18,450. This is 100 times the actual premium and could mislead the claim handler.

### Mismatch 2: Policy start date

The IT guide says CustomerHub and PolicyMaster always show the same policy start date.

I ran `python3 pull_claim.py C-1208`. CustomerHub showed 1 October 2021, while PolicyMaster showed 1 October 2026.

This five-year difference could lead to an incorrect decision about whether a customer has completed the required waiting period.

### Mismatch 3: PolicyMaster request limit

The IT guide says PolicyMaster allows 60 requests per minute for all users together.

I ran `python3 check_limit.py` twice. In both tests, the first 10 requests were answered, and the next five were refused because too many requests had been made.

The observed limit is 10 requests per minute. If our application assumes the limit is 60, it could cause failed policy checks, delay claims and disrupt branch office operations. IT should confirm how the limit is shared across users.

## 4. Trusted sources

According to the IT guide, PolicyMaster is the trusted source for policy information. CustomerHub only holds a copy of the policy start date.

For claim C-1208, Sneha Kulkarni claimed Rs 3,40,000 for knee replacement surgery on 20 November 2026. Her policy requires a waiting period of 24 months.

CustomerHub showed a start date of 1 October 2021, which would make the waiting period appear completed. However, PolicyMaster showed 1 October 2026, meaning only one month and 19 days had passed before the incident.

Using the CustomerHub date could lead to an incorrect approval and a potential payout of Rs 3,40,000.

Our current program only checks whether the claim is ready for assessment, the policy is active and a premium payment record exists. It does not check waiting periods. Therefore, an OK result does not mean the claim is approved for payment.

Source: IT guide and `python3 pull_claim.py C-1208`.

## 5. What we still need from IT

- Confirmation that Finance amounts are stored in paise.
- Confirmation that PolicyMaster should be used for policy start dates.
- Confirmation of PolicyMaster's current shared request limit.
- Guidance on how to connect to PolicyMaster without affecting existing users.
- Read-only access to a test copy of the systems until 6 January 2027.

We should confirm these findings with Farhan before building the real integration. Our application should not make changes to existing systems or make claim decisions when required information cannot be verified.