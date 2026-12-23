# Message to Farhan Ali, IT Manager

Write a short message (8 to 12 lines) to Farhan about what you found. It should be easy to say yes to.

**A good message:**

- Starts with thanks, and what you were doing.
- Gives each mismatch as a fact: what the guide says, what you saw, and how he can check it in one minute.
- Does not blame anyone. Guides get old.
- Asks one clear question for each mismatch.
- Asks for nothing more than you need (read-only, a test copy, an end date).

---

> ## Message to Farhan Ali, IT Manager

Hello Farhan Ali,

Thank you for sharing the IT guide. I have been evaluating four systems for ClaimDesk integration and found three discrepancies which I need to verify with you:

1. **Finance:** According to the IT guide, the amount is in rupees, however, in CSV `1845000` for the policy `MM-POL-23310` is equal to ₹18,450 when divided by 100. Please confirm that the file has amounts in paise.
2. **CustomerHub:** For claim C-1208, CustomerHub shows the value `2021-10-01`, and according to PolicyMaster it is `01/10/2026`. Please confirm which system provides the correct data and whether CustomerHub has to be updated.
3. **PolicyMaster:** IT guide suggests that the number of calls is 60 per minute. In my test calls 11 to 15 got error code HTTP 429 after the first 10 have been answered. Please confirm the current call limit.

Please also inform whether the tested version of the guide/file is an approved one.
Thanks for your help!
