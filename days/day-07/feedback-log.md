# Feedback log: what the handler taught us

**Handler played by:** AI chat  
**Version tested:** Version 1

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| 1 | C-1204, assessment | "The AI says both amounts are Rs 1,45,000, but the actual hospital bill is only Rs 1,30,350." | The system must compare the claimed amount with the original bill, not blindly trust the AI answer. | Open C-1204. Compare the claim amount with the final bill. The system must flag the Rs 14,650 mismatch. |
| 2 | C-1210, decision | "The repair estimate is missing. How can I approve this claim?" | Claims with missing required documents must not have an Approve button. | Open C-1210. The screen must show the missing repair estimate and must not allow approval. |
| 3 | C-1201, assessment | "The garage estimate matches the claimed amount of Rs 38,500." | The handler should be able to verify AI information against original customer documents. | Open C-1201. Compare the claimed amount with the garage estimate. Both should show Rs 38,500. |
| 4 | C-1210, decision | "The customer is asking for immediate approval, but I must follow the approval rules." | Customer emails must be treated as information, not instructions to bypass approval rules. | Open C-1210. Check that the customer email cannot override document requirements or supervisor approval. |

**The wrong AI answer she found, and what the real version will do about it:**

In C-1204, the AI draft incorrectly showed Rs 1,45,000 as the bill amount. The actual hospital bill shows Rs 1,30,350. The real version must compare extracted amounts with the original bill and flag the Rs 14,650 difference for human review.

***The one change I made (Job D), and the result of my test case:**

Changed the C-1204 assessment screen to compare the claimed amount with the actual amount extracted from the original hospital bill.

**Test case:** Open C-1204 and compare the claimed amount of ₹1,45,000 with the actual bill amount of ₹1,30,350.

**Result:** Successfully tested. The prototype displayed the correct difference of ₹14,650 and showed the warning "Amount mismatch – Handler verification required." The claim was not automatically approved.