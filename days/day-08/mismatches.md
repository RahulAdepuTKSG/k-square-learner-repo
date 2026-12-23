# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** The Finance CSV file stores the premium amount in rupees.
- **What I saw (and the command):** I ran `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`. The amount returned was 1845000, which is stored in paise. After dividing it by 100, the correct premium is Rs 18,450, as shown by `python3 pull_claim.py C-1204`.
- **What would go wrong if we trusted the guide:** The program would show Rs 18,45,000 instead of Rs 18,450, which is 100 times the actual premium and greater than the sum insured of Rs 5,00,000. This would display incorrect payment information and could mislead the claim handler.

## Mismatch 2: the policy start date

- **System:** CustomerHub and PolicyMaster.
- **The guide says:** CustomerHub copies the policy start date from PolicyMaster, and both systems always show the same date. We can read the date from either system.
- **What I saw (and the command):** I ran `python3 pull_claim.py C-1208`. CustomerHub showed the policy start date as 2021-10-01, but PolicyMaster showed 01/10/2026. There is a five-year difference. PolicyMaster is the trusted source for policy information, so we should use its date.
- **What would go wrong if we trusted the guide:** Sneha's knee replacement requires a 24-month waiting period. If the handler used the CustomerHub date, the waiting period would appear to be completed. According to PolicyMaster, the policy started only one month and 19 days before the incident, so the waiting period was not completed. Using the wrong date could lead to an incorrect claim approval and a potential loss of Rs 3,40,000 for Meridian.

## Mismatch 3: the PolicyMaster call limit

- **System:** PolicyMaster.
- **The guide says:** PolicyMaster allows 60 calls per minute for all users together.
- **What I saw (and the command):** I ran `python3 check_limit.py` twice. In both tests, the first 10 calls were answered, and calls 11 to 15 were refused with HTTP 429 (TOO MANY CALLS. TRY LATER). The observed limit is 10 calls per minute instead of the documented 60.
- **What would go wrong if we trusted the guide:** Meridian has around 25 claim handlers, and branch offices also use PolicyMaster. On a busy Monday morning, the program could exceed the actual call limit, causing requests to fail and delaying claim processing. It could also disrupt branch office operations. We should confirm the shared limit with IT and design our program to respect it.
