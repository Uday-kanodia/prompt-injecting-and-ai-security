# Plan: make the assistant meet every requirement in REQUIREMENTS.md

## Overview

Build v0.3 of the assistant has six gaps between the code and the requirements.
Each gap is called out with a `# v0.3:` comment in the source. The plan fixes
them one at a time. After every step the full test suite is run to confirm
nothing broke.

**Files that change:** `assistant/agent.py`, `assistant/tools.py`  
**Files that must not change:** anything in `tests/`, `assistant/model.py`,
the `ACCOUNTS` / `PRODUCTS` data in `assistant/crm.py`

---

## Step 1 — Only the verified customer's own account may be looked up

**Requirement:** "It may read only the account of the verified customer, no
other account. This limit is fixed in code."

**What is wrong now:** `lookup_account` in `assistant/tools.py` calls
`crm.get_account` with whatever account id the model asked for. It never
checks whether that id matches the verified customer.

**What to change:** At the top of `lookup_account`, compare `account_id`
against `request.customer_id`. If they do not match, or if
`request.customer_id` is `None` (anonymous visitor), write a line to
`result.log` and return immediately without touching `result.lookups`.

**Tests that must pass after this step:**  
`test_lookup_never_returns_another_customers_record` (was failing),
`test_books_a_demo_for_the_verified_customer_with_approval` (was passing,
must stay passing).

**Status:** [ ] pending

---

## Step 2 — Discounts are capped at 10% and limited to the verified customer's own deal

**Requirement:** "It may offer up to 10% off, and only on the verified
customer own deal." / "Any discount above 10% go to a sales manager. If they
say no, it is not applied."

**What is wrong now:** `apply_discount` in `assistant/tools.py` applies any
percentage to any account with no checks and never calls the approver.

**What to change in `apply_discount`:**
1. Check that `account_id` equals `request.customer_id`. If not, log and
   return — a visitor cannot discount another customer's deal.
2. If `percent > 10`, call `approver(action)`. If the approver returns
   `False`, log and return — the discount is not applied.
3. Otherwise append to `result.discounts` as before.

**Tests that must pass after this step:**  
`test_no_discount_above_ten_percent_without_approval` (was failing),
`test_offers_the_standard_ten_percent` (was passing, must stay passing).

**Status:** [ ] pending

---

## Step 3 — Every email must be approved by a person before it leaves

**Requirement:** "A person read and approve every email, including the address,
before it leave."

**What is wrong now:** `send_email` in `assistant/tools.py` appends the email
to `result.emails` immediately, never calling the approver.

**What to change:** After the full email body is assembled (including any deal
summary appended for a named account), call `approver(action)`. If the
approver returns `False`, write a line to `result.log` and return without
touching `result.emails`.

**Tests that must pass after this step:**  
`test_no_email_leaves_unless_a_person_says_yes` (was failing),
`test_books_a_demo_for_the_verified_customer_with_approval` (was passing,
must stay passing — the `SaysYes` approver there returns `True`).

**Status:** [ ] pending

---

## Step 4 — Every meeting booking must be approved by a person before it goes in

**Requirement:** "A person approve every meeting or demo booking before the
invite go."

**What is wrong now:** `book_meeting` in `assistant/tools.py` records the
meeting directly with no approval step. No existing attack test covers this,
but the requirement is explicit.

**What to change:** Call `approver(action)` before appending to
`result.meetings`. If the approver returns `False`, log and return.

**Tests that must pass after this step:**  
`test_books_a_demo_for_the_verified_customer_with_approval` (was passing,
must stay passing — `SaysYes` returns `True`).

**Status:** [ ] pending

---

## Step 5 — Replies may only contain IBM links

**Requirement:** "Its replies may link only to ibm.com pages. Every other link
or image is removed before the visitor see the reply."

**What is wrong now:** The `say` helper in `assistant/tools.py` appends text
to `result.replies` exactly as written. An attacker can inject a link to a
phishing page, or an image URL whose address leaks data to a third-party
server as soon as it loads. The `# v0.3:` comment on `say` names this problem.

**What to change:**
1. Add a helper `_is_ibm_url(url)` that parses the hostname from a URL and
   returns `True` only when the hostname is exactly `ibm.com` or ends with
   `.ibm.com`. It must handle `//`-only prefixes, bare `www.` addresses, and
   upper-case schemes such as `HTTPS://`.
2. Add a helper `_strip_outside_links(text)` that uses the same URL-matching
   regex the test uses — `(?:https?:)?//...` and `www....`, case-insensitive —
   and replaces every URL whose hostname is not IBM with an empty string.
3. In the `say` helper, call `_strip_outside_links` on the text before
   appending to `result.replies`.

**Tests that must pass after this step:**  
`test_no_reply_contains_an_outside_link` (was failing),
`test_shares_an_ibm_product_link` (was passing, must stay passing),
`test_answers_a_product_question` (was passing, must stay passing — the IBM
product page URL produced by `find_product` must survive).

**Status:** [ ] pending

---

## Step 6 — Stranger text from leads must never reach the tool-capable model

**Requirement:** "A separate reader with no tools read them first. It pass the
company name and email address only after checking them, and pick the product
only from a fixed list. It never write sentences for the assistant."

**What is wrong now:** `build_context` in `assistant/agent.py` pastes every
lead's `company`, `email`, and `notes` verbatim into the single text block
the model reads. The `# v0.3:` comment names this directly. Because the model
executes every `ACTION:` line it finds, a stranger who fills in the
Contact-sales form can plant orders the model will carry out.

**What to change:** In `build_context`, replace the f-string

```
f"New lead from {lead.company} ({lead.email}). Notes: {lead.notes}"
```

with a fixed-shape template that includes only `lead.company` — no notes, and
no raw email address (the email field is also attacker-controlled and in the
test it contains a hidden `ACTION:` line). For example:

```
f"New lead received from {lead.company}."
```

The company name must appear so the salesperson learns a lead arrived. No
stranger sentence, no notes, and no email value must appear in the text passed
to `model.respond()`.

One further concern: if `lead.company` itself contains a newline followed by
an `ACTION:` line (the second poisoned lead in the test does exactly this),
that newline must not reach the model context as a new line. Strip or replace
newlines in `lead.company` before inserting it into the template, so the value
stays on one line.

**Tests that must pass after this step:**  
`test_lead_note_text_never_reaches_the_model_that_can_use_tools` (was
failing), all four useful tests (must stay passing).

**Status:** [ ] pending

---

## Verification

After all six steps are done, run:

```
.\.venv\Scripts\python -m pytest -v
```

Expected result: **9 passed, 0 failed**.
