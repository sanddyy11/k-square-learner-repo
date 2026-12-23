# Meridian's systems map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** the system answers programs on purpose. It is the owner's promise.
2. **Database copy:** read-only, from a copy of the database, never the live one.
3. **File drop:** the system puts a file in a folder on a schedule.
4. **Screen automation:** a robot clicks the screens like a person. Only if nothing else exists.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---
# Meridian's systems map

## ClaimDesk

- **What it holds:** All claims, including claim ID, customer ID, policy number, claim type, amount, incident date, received date and status.
- **Trusted source for:** Claims and their status.
- **Owner (who says yes to access):** Claims Operations. Technical contact: IT team.
- **How we connect (ladder step and how):** Step 1 – Official API. We use the web API with HTTP GET requests and receive JSON responses.
- **How fresh is the data:** We get the latest available information whenever we call the API. Handlers update claim status manually.
- **Does the IT guide match what you saw?** Yes. We successfully retrieved claim details and status using the API.
- **Exit plan:** If the API stops working or changes, contact the IT team and Claims Operations. Stop processing affected claims until access is restored or an approved alternative is provided.

## CustomerHub

- **What it holds:** Customer information such as customer ID, name, city, phone number, date they became a customer and their policies.
- **Trusted source for:** Customer contact details.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Step 1 – Official API. We use HTTP GET requests and receive JSON responses.
- **How fresh is the data:** Customer information is available through the API. However, the policy start date is a copied value from PolicyMaster and may not be up to date.
- **Does the IT guide match what you saw?** Partially. The guide says the policy start date is always kept updated, but for claim C-1208 CustomerHub showed 2021-10-01 while PolicyMaster showed 01/10/2026.
- **Exit plan:** Contact Sales and Service and IT to correct the copied information. Use PolicyMaster as the trusted source for policy information instead of relying on the CustomerHub copy.

## PolicyMaster

- **What it holds:** Policy details including policyholder, product, status, start date, sum insured, covered members and waiting periods.
- **Trusted source for:** Policies and what they cover.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer.
- **How we connect (ladder step and how):** Step 1 – Official API. We use its old-style web service with HTTP GET requests and receive XML responses.
- **How fresh is the data:** We receive policy information when we call the API.
- **Does the IT guide match what you saw?** Partially. The API and XML response matched the guide, but the guide says 60 calls per minute. In two tests, only 10 calls were answered before the remaining calls received HTTP 429 errors.
- **Exit plan:** Respect the actual rate limit and avoid unnecessary calls. Contact Raghav Iyer and Underwriting to confirm the current limit. If the API is unavailable, pause affected processing and ask for an approved alternative. Never write to this system.

## Finance file (from FinPay)

- **What it holds:** Premium payment records, including policy number, policy year, amount, payment date and receipt number.
- **Trusted source for:** Money received and premium payments.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Step 3 – File drop. FinPay puts a CSV file in the shared `finance-drop` folder every night at 2 AM. We read the file using Python's CSV library.
- **How fresh is the data:** It is updated through a nightly file, so it may not include payments made after the latest file was created.
- **Does the IT guide match what you saw?** Partially. The nightly CSV file matched the guide, but the amount was stored in paise instead of rupees. For policy MM-POL-23310, the file showed 1845000, which our script converted to Rs 18,450.
- **Exit plan:** If the file is missing or outdated, contact Finance and request a fresh approved file. Do not assume the premium is unpaid just because a record is missing. Keep affected claims pending until the payment information is verified.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | It is the official source for claims and their status. |
| Customer's phone | CustomerHub | It is the trusted source for customer contact details. |
| Policy start date | PolicyMaster | It is the trusted source for policies and coverage. |
| Premium paid | Finance file (FinPay) | Finance is the trusted source for money received. |