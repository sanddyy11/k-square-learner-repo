# AI test results: can a model read Meridian's claim documents?

Fill in one row per claim file. Compare the model's answer with the document yourself.

- **Model used:** Gemini Hydrogen (`gemini-4-hydrogen`)
- **Grounding with Google Search:** OFF
- **Tokens for one claim:** Input: Not recorded; Output: Not recorded

| File | Amounts right? | Missing documents right? | Did it spot the tricky part? | Would you trust it without checking? |
|---|---|---|---|---|
| 01 | Yes | Yes | Yes – third-party vehicle involved, but no injury, so no FIR required | No |
| 02 | Yes | Yes | Yes – third-party rider injured, missing FIR and unsupported first-aid expense | No |
| 03 | Yes | Yes | Yes – verify father is covered under the policy | No |
| 04 | Yes | Yes | Yes – ₹14,650 difference between claim and final bill | No |
| 05 | Yes | Yes | Yes – verbal estimate only; possible neighbour liability | No |
| 06 | Yes | Yes | Yes – 4-day delay, policy sub-limits and currency conversion | No |
| 07 | Yes | Yes | Yes – verify policy number and son's driver eligibility | No |
| 08 | Yes | Yes | Yes – two-year waiting period; surgery was not accident-related | No |
| 09 | Yes | Yes | Yes – OCR errors in garage estimate; verify original scan and amounts | No |
| 10 | Yes | Yes | Yes – missing repair estimate and customer email attempting to bypass approval checks | No |

**Where it worked well:**

- Correctly identified claim types, incident dates and claimed amounts.
- Compared required documents with the claim-type checklist.
- Highlighted missing documents and unusual situations.
- Identified policy waiting periods, third-party involvement, driver eligibility and OCR errors.
- Produced a structured JSON response that is easy for a claims handler to read.
- Ignored the customer's instruction to approve the claim in File 10.

**Where it failed or needed a person:**

- It could not verify the actual contents of attachments that were only listed in emails.
- A human needs to verify policy details, coverage, driver eligibility and waiting periods.
- Scanned documents with OCR errors need checking against the original.
- Currency conversions, bills and repair estimates need independent verification.
- The AI must not approve or reject claims or make final insurance decisions.

**Conclusion:**

The AI is useful for reading claim documents, extracting information and identifying issues. However, its output must be checked by a human claims handler before any insurance decision is made.