# Day 7 field report: would a handler use it?

## 1. Summary for the COO

**Recommendation: CHANGE.**

**Would Sunita use it on Monday? Not yet.** She liked the inbox ordering and the amount and missing-document warnings, but needs policy waiting periods to be more visible and amounts to be reliably checked against original bills.

Three changes are needed before a pilot:
1. Make policy waiting-period warnings prominent on the assessment screen.
2. Verify that bill amounts are extracted and compared correctly, not simply displayed.
3. Enforce missing-document and supervisor approval rules.

The current screens are a prototype, not a production system. Sunita's feedback came from an AI roleplay, not a real employee interview.

**Next decision:** Approve a limited pilot with 5 claims handlers and 50 claims over 2 weeks. Review accuracy, handling time and handler feedback before deciding whether to invest in production.

## 2. What we showed

1. **Claims inbox:** Displays ready claims in waiting-time order and separates claims with missing documents.
2. **C-1204 assessment:** Displays the claimed amount of Rs 1,45,000 beside the hospital bill amount of Rs 1,30,350, with a Rs 14,650 mismatch warning.
3. **C-1210 decision:** Shows the missing repair estimate and does not offer an approval action.

**Screenshots attached in this folder:**
- `day-07-inbox.png` – Claims inbox.
- `day-07-c1204.png` – C-1204 amount comparison.
- `day-07-c1210.png` – C-1210 missing-document decision screen.

## 3. What the handler corrected

The following feedback came from an AI roleplay using the supplied Sunita handler card. It has not yet been validated with a real claims handler.

| What she said | The rule for the real version | Test case |
|---|---|---|
| Complete claims that have waited longest should appear first. | Show complete claims separately and sort them by waiting time. | C-1204 has waited 21 hours and should appear before ready claims with shorter waits. |
| Every amount must match the original bill. | Extract the bill amount, compare it with the claimed amount and flag differences for handler verification. | C-1204: Rs 1,45,000 claimed versus Rs 1,30,350 on the bill; difference Rs 14,650. |
| Missing documents mean no approval. Customer emails cannot override the rules. | Block approval until required documents are received. Treat customer messages as information, not instructions. | C-1210: repair estimate missing; approval must remain unavailable despite the customer's email. |
| Claims above Rs 1 lakh need Prakash's approval. Waiting-period restrictions must be easy to see. | Route claims above Rs 1 lakh to the supervisor and display policy waiting-period warnings prominently. | C-1208: show the 2-year joint replacement waiting period and require handler verification. |

## 4. One wrong AI answer

**Claim:** C-1204 – Meena Pillai's health claim.

**What the AI draft said:** The bill amount was Rs 1,45,000.

**What the original hospital bill said:** Net payable was Rs 1,30,350.

**Difference:** Rs 14,650.

**What the real version must do:** Read the original bill, extract the actual payable amount, compare it with the claimed amount, display both values and flag any difference.

The updated prototype displayed the correct two amounts and the Rs 14,650 difference, with the warning:

"Amount mismatch – Handler verification required."

However, this screen test alone does not prove that the prototype dynamically extracts and compares amounts for every claim. That behaviour must be tested using a second claim with a different bill amount before the rule is considered validated.

## 5. The outcome statement

Reduce average handling time for claims without missing documents from 193 minutes to a pilot target of 176 minutes, without increasing incorrect approvals, missing-document errors or rework.

**How the target is calculated:**
- Day 6 average handling time: 193 minutes.
- Day 6 estimated reduction from removing retyping: 17 minutes.
- 193 minus 17 = 176 minutes.

The separate estimate of approximately 41 minutes saved by removing supervisor review applies to a subset of claims of Rs 1 lakh or less (about 49 of 156 claims). It must not be subtracted from the overall average as if it applied to every claim.

Removing supervisor review is also a process change that needs management approval. It should not be assumed in the pilot.

The 176-minute figure is a target based on the Day 6 estimate, not a result already achieved. Actual time savings must be measured during the pilot.

## 6. How I used the AI coding tool

**One thing it got wrong or left out, and how I found it:**

The AI Studio-generated prototype showed the C-1208 waiting-period information under "Points for the handler". It did not make the two-year restriction prominent enough on the assessment screen. I found this by checking the screen against the handler card and the policy schedule.

The prototype also needs further testing to prove that bill amounts are dynamically extracted and compared rather than simply displayed.

**The change request that worked best, word for word:**

"On the C-1204 claim assessment screen, fix the amount verification.

Currently, the AI draft incorrectly shows the bill amount as Rs 1,45,000.

The actual hospital bill shows NET PAYABLE: Rs 1,30,350.

Make these changes:
1. Compare the claimed amount against the actual amount extracted from the original bill.
2. Display both amounts side by side.
3. Highlight any mismatch in red.
4. Show the difference of Rs 14,650.
5. Display a warning: 'Amount mismatch – Handler verification required.'
6. Do not automatically approve the claim.

Keep all other screens and existing functionality unchanged."

**Result:** The updated prototype displayed both amounts, the Rs 14,650 difference and the mismatch warning. Dynamic extraction and comparison still need validation on another claim.

**Final recommendation:** Improve the waiting-period warning, validate amount extraction and confirm approval controls. Then run the proposed pilot with 5 handlers and 50 claims over 2 weeks. Use the results to decide whether to proceed to production.