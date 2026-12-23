# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.
## Mismatch 1: Finance amount

- **The guide says:** Finance stores the premium amount in rupees.
- **What I saw (and the command):** I ran `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`. The CSV showed `1845000`, but our script divides this amount by 100 and displays Rs 18,450. This means Finance stores the amount in paise, not rupees.
- **What would go wrong if we trusted the guide:** We would read the premium as Rs 18,45,000 instead of Rs 18,450. This could cause incorrect financial calculations and confusion during claim assessment.

## Mismatch 2: CustomerHub and PolicyMaster policy start date

- **System:** CustomerHub and PolicyMaster.
- **The guide says:** CustomerHub's policy start date is copied from PolicyMaster and IT keeps it updated, so both systems should always show the same date. The guide says PolicyMaster is the trusted source for policies and what they cover.
- **What I saw (and the command):** I ran `python3 pull_claim.py C-1208`. CustomerHub showed the policy start date as `2021-10-01`, but PolicyMaster showed `01/10/2026`. According to the guide's date format, PolicyMaster means 1 October 2026. The two systems do not match.
- **What would go wrong if we trusted the guide:** If we trusted the CustomerHub copy, we might think Sneha's 24-month joint replacement waiting period had already finished. But PolicyMaster shows the policy started in October 2026, so the waiting period has not finished by the incident date in November 2026. This could lead to an incorrect coverage decision and financial loss for Meridian.

## Mismatch 3: PolicyMaster API call limit

- **System:** PolicyMaster.
- **The guide says:** PolicyMaster allows 60 calls per minute for all users together.
- **What I saw (and the command):** I ran `python3 check_limit.py` twice, waiting one minute between the tests. In both tests, the first 10 calls were answered, but calls 11 to 15 were refused with HTTP 429 and the message `TOO MANY CALLS. TRY LATER.` Only 10 calls were answered in each test.
- **What would go wrong if we trusted the guide:** If we build our program assuming 60 calls per minute are allowed, it may send too many requests. PolicyMaster could refuse requests, and claims handlers and branch offices may not get the policy information they need. This could delay claim assessments and affect normal branch-office work.
