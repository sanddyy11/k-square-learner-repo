# Decision: What We Will Solve for Meridian Mutual

### 1. The business problem, in one sentence:
Meridian Mutual takes too long to process claims because of unnecessary manual work, waiting time, missing-document follow-ups, and avoidable supervisor approvals.

### 2. Today (the baseline, from the log):
- A claim without missing documents takes **193 minutes** in total, of which **77 minutes** are work and **116 minutes** are waiting.
- The longest wait is before **Sent back by supervisor**, at about **46.2 minutes**.
- **44 of 200 claims** went round the missing-documents loop and took about **64.5 hours each**.
- The supervisor signed **166 claims** of Rs 1 lakh or less, which the procedure says do not need a supervisor.

### 3. The new process (to-be):
- Delete the unnecessary **Data entry** step to avoid retyping information.
- Use normal code for fixed checks, document arrival, and the Rs 1 lakh supervisor-approval threshold.
- Use AI to read claim documents, extract information, and flag missing or unusual details.
- A claims handler checks the AI output and handles exceptions.
- A human makes the final claim approval or rejection decision. AI does not approve or reject claims.

### 4. How we will know it worked:
Measure the average processing time for claims without missing documents again after the change.

Our baseline is **193 minutes**. The estimated new average is **111 minutes**, which is **42% faster**.