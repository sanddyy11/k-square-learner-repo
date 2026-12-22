# Decision: commit, change or stop

## 1. My recommendation

**CHANGE**

We should improve the prototype and validate it with real claims handlers before investing money in a production version because testing identified an incorrect AI bill amount.

## 2. What the prototype showed us

**Two things that worked:**

1. C-1201: The claimed amount of ₹38,500 matched the original garage estimate. The amount verification was correct.
2. C-1210: The prototype identified the missing repair estimate and highlighted that supervisor approval is required for claims above ₹1 lakh.

**The one thing that must change first:**

C-1204: The AI incorrectly showed the bill amount as ₹1,45,000 instead of ₹1,30,350. The prototype was improved to identify the ₹14,650 difference and display a warning for handler verification.

Note: These findings came from prototype testing, not a completed test with a real handler.

## 3. Three checks before we spend money

- **Is faster claims handling a top-five company priority?** Ask the COO and confirm it against Meridian Mutual's business priorities.
- **Can the COO approve the supervisor rule?** Confirm with the COO and the relevant claims or compliance team who has authority to approve the new workflow.
- **Are we fixing the real bottleneck?** Day 6 showed that claims without missing documents take 193 minutes. The estimated improvements are 17 minutes from removing retyping and about 41 minutes from reducing supervisor involvement for claims of ₹1 lakh or less. This suggests an estimated new time of 135 minutes. We should also measure how much time is actual work versus waiting.

## 4. The outcome statement

Reduce average claims handling time from **193 minutes to 145 minutes** for claims without missing documents by **31 March 2027**, without increasing incorrect approvals, missing-document errors or rework.

The 145-minute target is a cautious initial target compared with the estimated 135 minutes.

## 5. What the first real version must do

1. **Amount verification:** Compare the claimed amount with the actual amount in the original bill and flag mismatches for human review.
2. **Missing documents:** Do not allow approval while required documents are missing.
3. **Supervisor approval:** Claims above ₹1 lakh must go to Awaiting supervisor and require supervisor approval.

## 6. What is not built yet

The prototype only demonstrates the screens and sample claim workflow. It does not yet provide:

- Real customer data and live insurance system integration.
- Reliable automatic document extraction and verification.
- Actual supervisor approval and notification workflow.
- Secure user authentication and role-based access.
- Permanent database storage and audit history.
- Real payment or reimbursement processing.

These features must be developed, secured and tested before production use.

**Final recommendation: CHANGE the prototype, validate it with two real claims handlers, measure the results and then decide whether to commit to production development.**