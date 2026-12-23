]Day 8 field report: Meridian's systems
1. Summary for the COO

I tested the four systems behind the claims team and found three issues. We still need to confirm the unit Finance uses for premium amounts, CustomerHub and PolicyMaster show different policy dates, and PolicyMaster refused requests after about 10 successful calls in our tests.

Left unresolved, these could lead to wrong premium calculations, wrong waiting-period decisions and delays in getting policy information.

The date difference on C-1208 needs a closer look, because one date may be the original policy date and the other a later renewal.

My recommendation: Before we build the production integration, we should ask IT to verify the Finance amount unit, share the policy history for C-1208 and confirm a safe request limit for PolicyMaster.

2. The four systems, in one line each
ClaimDesk: Holds claim details, such as claim number, amount, incident date and claim status.
CustomerHub: Holds customer details such as name, phone number and city, plus a copy of the policy start date.
PolicyMaster: Holds policy details such as status, dates, sum insured, covered members and waiting periods.
Finance (FinPay): Sends premium payment records as a CSV file every night at 2 AM.
3. The three mismatches, and why they matter for claims
Mismatch 1: Premium amount units

The IT guide says the Finance amount is in rupees. But the Finance file shows 1845000 for policy MM-POL-23310. My corrected pull_claim.py script divides this by 100 and displays ₹18,450.

In other words, the script treats the value as paise. Finance still needs to confirm the unit and amount before we treat ₹18,450 as the verified premium.

If the value is in paise and we read it as rupees, we would overstate the premium 100 times over and get our financial calculations wrong.

Mismatch 2: Policy start dates

According to the IT guide, CustomerHub copies the policy start date from PolicyMaster and keeps it up to date. For claim C-1208, however, CustomerHub shows 2021-10-01 and PolicyMaster shows 01/10/2026.

Both are 1 October, just in different years. CustomerHub may be showing when the policy first began, and PolicyMaster when it was renewed. We can't say either date is wrong until we've checked the policy history.

This matters because the 24-month waiting period for joint replacement depends on the correct policy history and on whether cover was continuous. Relying on just one date could lead to the wrong coverage decision.

Mismatch 3: PolicyMaster request limit

The IT guide gives a limit of 60 requests per minute across all users together. In two tests, though, only the first 10 calls went through. Calls 11–15 were refused with HTTP 429 (too many requests).

If our program trusts the documented limit, it may send too many requests. That could delay policy information for claims handlers and disrupt work at the branches.

4. Trusted sources

The IT guide names PolicyMaster as the trusted source for policy and coverage details, so that's where we should look for policy rules and waiting periods.

For C-1208, though, we have two different dates: 1 October 2021 in CustomerHub and 1 October 2026 in PolicyMaster. C-1208 is a health claim, and PolicyMaster lists a 24-month waiting period for joint replacement. The output doesn't tell us whether this claim is for a joint replacement.

We need IT to share the policy history, including the original start date, renewal dates and whether cover continued without a break. Until then, we can't say whether the waiting period has been completed.

My script's basic policy check returned OK, but it only looks at claim status, policy status and whether there's a Finance payment row. It doesn't check waiting periods or treatment coverage. So OK doesn't mean the claim is approved or payable.

5. What we still need from IT
Confirm whether Finance stores amounts in paise or rupees, and verify the premium for policy MM-POL-23310.

Share the policy history for C-1208, including the original start date, renewals and continuity of cover.
Confirm which date to use when checking waiting periods.
Confirm the current safe request limit for PolicyMaster and how programs should handle refused requests.
Confirm which policy checks are needed before a claim is ready for assessment, including waiting periods and covered members.

Recommendation: Let's settle these questions with IT before building the production integration. Claim decisions should rest on verified information, and the integration should stay within PolicyMaster's confirmed request limit.

Appendix: Testing evidence
Finance: grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv found the raw amount 1845000. The corrected pull_claim.py script divides it by 100 to display ₹18,450. Finance still needs to confirm the unit.
Policy dates: python3 pull_claim.py C-1208 showed 2021-10-01 for CustomerHub and 01/10/2026 for PolicyMaster.
PolicyMaster limit: I ran python3 check_limit.py twice, waiting one minute between runs. Both times, the first 10 calls succeeded and calls 11–15 received HTTP 429.