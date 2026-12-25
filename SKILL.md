---
name: bounty-gate-checks
description: "Check whether a bounty, contest, hackathon, grant or money-making lead is worth doing — verify eligibility, entry fees, delivery route, payout terms and hidden gates from the official rules before starting work. Use when a user shares a bounty or contest post and asks if it is legit, whether they are eligible, or whether it is worth entering."
---

# Bounty and contest gate checks

A bounty post is marketing. The rules page, the sign-up flow, and the terms
are the truth. Never recommend entering — and never declare something
impossible — until the gates below have been checked against an
authoritative source, in this order. A failed decisive gate early saves
hours of wasted work later.

## 1. Check the delivery route from the rules

- Read the competition rules text before you state how to enter.
- Treat the requirements list as a checklist to verify item by item.
- Follow the rules text when it conflicts with the requirements list or
  with the promotional post.
- Quote the rules wording that sets the delivery route when you report it.
- Name the delivery route — public repository, source bundle, transcript
  bundle, recording, form submission, or another route — only after you
  have read it in the rules. Do not assume a public GitHub repo is
  required, and do not assume it is accepted.

## 2. Check eligibility before you recommend a bounty

- Check the residence-country list in the sign-up flow **and** the
  eligibility list in the terms; they are not always the same list.
- Check the other common gates: minimum age, real-name / KYC
  verification, same-name bank card or phone number, account age,
  existing subscription, invite code, and whether entries from your
  region have ever been paid.
- Treat an unconfirmed eligibility gate as unconfirmed, and say which
  check remains.
- Pick another bounty when a decisive eligibility gate fails. Do not
  suggest workarounds that misrepresent residence or identity.

## 3. Check fees and paid tools live before you promise them

- State the entry fee and any required subscription cost before asking
  the user to approve anything.
- If a "free" route depends on a tool, check that tool in the account
  that will actually use it: read the upgrade marks in the model/tool
  picker, the credits per generation, and the free generations per day
  from the live account or pricing page — not from the promotional post.
- Ask for explicit approval before paying an entry fee or buying a
  subscription. A free entry is not automatically a worthwhile entry;
  estimate the hours it will cost.

## 4. Check payout and deadline

- Confirm how winners are paid (platform balance, bank transfer, crypto,
  gift card), the minimum withdrawal threshold, and whether that payout
  rail works in the user's country.
- Re-pull the deadline from the live source in the same turn you mention
  it, convert it with a tool rather than mental timezone math, and state
  it in UTC and the user's local time together. A wrong "expired"
  verdict costs real options.
- Check the originality / automation rules: some programs disqualify
  AI-generated or automated entries, require a witnessed build process,
  or limit entries per account. Enumerate **all** acceptance gates before
  designing an entry plan, not after building.

## 5. Present each gate with its source

Report a short gate table, for example:

| Gate | Status | Source |
|---|---|---|
| Delivery route | ✅ source bundle accepted | rules page, "Submission" section |
| Residence eligibility | ❌ country not listed | sign-up flow country list |
| Entry fee | ✅ free | requirements list |
| Payout rail | ⚠️ unchecked | — |

- Report each gate as checked or unchecked and name the source you read.
- Say what remains unchecked when you cannot check a gate yourself.
- Ask the user only about the one decisive gate you cannot check,
  instead of guessing that it passes or re-asking every detail.
- End with a verdict before the how-to: worth doing / watch / skip,
  with the decisive reason first.

## Alternatives for better results

- Choose a bounty with no paid-tool gate when the paid route costs more
  than the user will approve.
- Reuse a workflow you already validated live instead of promising a new
  free route you have not checked.
- When a lead is real but the window has closed (invite codes exhausted,
  hotspot already owned by someone else), say so plainly and record what
  would have to change for it to become worth doing.
