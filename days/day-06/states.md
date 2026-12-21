# The new claim flow, as a state machine

A **state** is where a claim is right now (like the status of a food order: placed, preparing, out for delivery, delivered).
A **move** takes a claim from one state to the next. Each move is triggered by a person, plain code, or AI.

## States

Received, Documents incomplete, Ready for assessment, Awaiting supervisor, Approved, Rejected, Paid

## Moves

| From | To | When | Triggered by |
|---|---|---|---|
| Received | Documents incomplete | a required document is missing | code |
| Received | Ready for assessment | all required documents are there | code |
| Documents incomplete | Ready for assessment | the customer sends the missing document | code |
| Ready for assessment | Approved | amount up to Rs 1 lakh, handler agrees | person |
| Ready for assessment | Awaiting supervisor | amount above Rs 1 lakh | code |
| Awaiting supervisor | Approved | supervisor agrees | person |
| Awaiting supervisor | Ready for assessment | supervisor sends it back | person |
| Ready for assessment | Rejected | not covered by the policy | person |
| Approved | Paid | payment confirmed by Finance | person |

## One move that must never happen

**Received → Paid**

Why: A claim must not be paid immediately after it is received. It must first pass document checks, assessment, and the required approval process. Finance must confirm payment only after approval.

## Role of AI

AI can read and summarize claim documents and highlight missing or unusual information. However, AI must not approve, reject, or pay a claim. A person remains responsible for claim decisions.