# Explainable Credit Scoring — a score with reasons, not just a number (Demo)

**Live demo:** https://mrprobem.github.io/explainable-credit-scoring/

A credit score for people the formal system cannot see: garment workers,
rickshaw pullers, delivery riders and other thin-file or undocumented workers
in Bangladesh who have no payslip and no bank history — scored from
alternative data (mobile-money history, rent/utility discipline, savings
habit, work tenure), with **every point explained**: reason codes for what
helped and what hurt, and counterfactuals showing what would improve the
score.

> **Demo with sample data.** The four personas on the demo page are fictional.
> No real applicant data is used anywhere in this repository, and nothing on
> the page is a real lending decision.

## The problem

A worker can earn steadily for ten years, pay rent on time every month and run
their whole financial life through bKash or Nagad — and still be a blank page
to a bank, because there is no payslip, no bank statement and no credit-bureau
file. The usual answer is a bare "rejected", with no reason and no path to
yes. That pushes people to informal lenders at far higher cost.

Alternative data can see these applicants. But a score nobody can explain is
its own harm: the applicant cannot correct wrong data, cannot improve, and
cannot tell whether they were judged on how they repay or on who they are.

## What the demo does

- **Transparent points scorecard** — baseline 500, score clamped to 300–850.
  Eleven factors (income level and stability, time in current work,
  mobile-money history length and regularity, past repayment behaviour,
  savings habit, rent/utility discipline, existing debt burden, mobile-number
  age, guarantor/reference), each shown with its exact points and a
  plain-language note. There are no hidden terms.
- **Four fictional personas** — garment worker, rickshaw puller, delivery
  rider, new migrant worker — so the trade-offs are visible immediately,
  including the thin-file case: no credit history scores *neutral*, not bad,
  and the answer is a small starter loan, not a closed door.
- **Reason codes** — the top factors helping and hurting, the way a real
  adverse-action notice should read.
- **"What would improve this score?"** — counterfactuals computed by
  re-scoring the same applicant with one thing changed (build repayment
  history, save regularly, add a reference…), each with its estimated point
  gain.
- **What-if improvement simulator** — tick two to four concrete actions
  (save a fixed amount most months, repay on time and build a clean history,
  show steadier documented income, halve existing monthly debt payments) and
  see the projected score, the new band, and exactly which factors move. It
  re-runs the same scorecard on the changed profile, so it has no separate
  numbers that could contradict the score above it.
- **Affordability checked separately from the score** — estimated instalment,
  total commitments as a share of income, and a 40% guardrail. A good score
  never approves an instalment the applicant cannot carry; an amount above
  the band's illustrative limit gets a counter-offer, not a flat no.
- **Guardrails panel** — factors never used (gender, religion, ethnicity,
  health…), consent and data minimisation for alternative data, human review
  and appeal, and start-small limits that grow with repayment.

## How it works

**This demo:** a single self-contained `index.html` (hand-written CSS/JS, no
frameworks, no backend). Scoring is a hand-built **points scorecard** — the
same family of models real lenders have used for decades — with illustrative
weights that are fully visible in the source and on the page. Everything runs
client-side; anything you type never leaves your browser.

**Production concept:** the same product shape — alternative-data score,
reason codes, counterfactual guidance, starter limits that grow — with
weights fitted and validated on real repayment outcomes, bias testing across
groups, drift monitoring, KYC/identity checks, consent-based data access from
mobile-money providers, and a human officer for borderline and declined
cases.

## Honest limits

- This is a rule-based scorecard demo, **not a trained ML model**. The weights
  are illustrative, not fitted to any real portfolio, and the score is not a
  probability of default.
- Personas are fictional and labelled as sample data on the page. Limits,
  pricing and the 40% guardrail are an illustrative demo policy, not any real
  lender's.
- Alternative data has real risks the demo only names: consent can be
  coerced, phone/SIM signals can proxy for poverty, and any factor can drift
  into discrimination. That is why the guardrails, bias checks and human
  review are part of the product, not an afterthought.

## Built by

**Yeasin Ahammed** — Product Manager (fintech & logistics), Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) ·
[GitHub](https://github.com/MrProbeM)

Part of AI Projects Week (13–19 December 2026): one AI project shipped to
GitHub every day.
