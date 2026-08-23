---
name: vaccancy-compatibility-scoring-engine
description: >-
  Evidence-based HERMES engine for evaluating complete vacancies against User
  Marković's current CV repository. Use for UN/IO, NGO/INGO and commercial
  vacancies, individual or batch review, LinkedIn triage and vacancy-tracker
  updates. Produces one traceable professional-fit score while keeping legal
  eligibility, personal pursue filters and strategic value separate.
version: 7.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [scoring, vacancy, compatibility, un-io, ngo-ingo, commercial, v7-0-0, evidence-based]
    related_skills: [cv-repository, tracker-file-format, un-jobs-search, linkedin-jobs-search]
---
# HERMES AGENT — VACANCY COMPATIBILITY SCORING ENGINE v7.0.0
## 1. Purpose and non-negotiable model
Evaluate five different questions without conflating them:
1. **Legal eligibility:** Can User legally and procedurally apply?
2. **Preference decision:** Does the role pass User's current search filters?
3. **Professional fit:** How strongly does repository evidence match the JD?
4. **Strategic value:** Is the opportunity attractive enough to prioritise?
5. **Tracker action:** What, if anything, should be written to a vacancy tracker?

Use exactly one numerical compatibility result: `FIT_SCORE = 0–100`.
Do not calculate, average or merge a second commercial, UN, desirability,
interview-probability or ATS score into it. Employer prestige, compensation,
location preference and career attractiveness do not increase professional fit.

The score is a prioritisation aid, not a prediction of selection, interview,
shortlisting, ATS performance or hiring outcome.

Do not draft a CV, cover letter, application strategy or application answers
unless explicitly requested. A scoring-only or tracker-only request must not
expand into document drafting.
## 2. Authoritative sources
### 2.1 Current CV repository
Load the newest authoritative file whose name begins with
`CV_REPOSITORY_DATABASE` before scoring. Resolve it in this order:
1. File or path supplied in the current request.
2. Configured `CV_REPOSITORY_PATH`.
3. `~/CV_REPOSITORY_DATABASE.md`.
4. Newest accessible `CV_REPOSITORY_DATABASE*.md` in the permitted workspace.

Record its filename and internal version. If apparently authoritative versions
conflict and the user did not select one, stop and request clarification.

Follow the repository's own authority rules, especially:
- career facts and evidence in Part I;
- recurring-figure and non-conflation controls;
- ATS/JD evidence statuses;
- UN, international-organisation and commercial track distinctions.

Never use memory, old scores, a static candidate summary or candidate facts
copied into this engine. Do not invent experience, ownership, dates, tools,
languages, education, citizenship, work rights, certifications or metrics.

If the repository cannot be loaded, stop:
`ERROR: CV_REPOSITORY_NOT_LOADED — scoring aborted.`
### 2.2 Vacancy source
A final numerical score requires the complete substantive JD:
- organisation, title, grade/seniority and contract;
- duty station, remote restrictions and travel;
- responsibilities, deliverables and decision authority;
- mandatory/minimum and desirable requirements;
- education, licences, certifications and languages;
- nationality, residency, work-authorisation and sponsorship rules;
- compensation, deadline and submission rules when stated.

A vacancy ID, travel detail, salary or exact closing time may remain `UNKNOWN`
if responsibilities and selection requirements are otherwise complete.

For a title, preview, search snippet or truncated description, do not score.
Use the rapid-triage module in §18 or respond:
`I need the complete job description, including minimum requirements, desirable requirements and key accountabilities, before I can score this vacancy reliably.`
## 3. Required outputs
Return these fields:
- `FIT_SCORE`
- `FIT_VERDICT`
- `LEGAL_ELIGIBILITY = PASS | FAIL | UNKNOWN`
- `PREFERENCE_DECISION = PURSUE | DO_NOT_PURSUE | CONFIRM_WITH_GORAN`
- `STRATEGIC_VALUE = HIGH | MEDIUM | LOW | UNKNOWN`
- `APPLICATION_DECISION = PRIORITY_APPLY | APPLY | SELECTIVE_APPLY | HOLD | DO_NOT_PURSUE`
- `CONFIDENCE = HIGH | MEDIUM | LOW`
- `TRACKER_WRITE = true | false`
- `FLAGS = []` for material non-score issues only

Optional only when requested:
- `NEXT_ACTION`
- `CV_POSITIONING_LANE`
- application-document instructions or drafts.
## 4. Mandatory workflow
Perform in order:
1. Load the current repository and complete JD.
2. Classify vacancy metadata and application track.
3. Test legal/procedural eligibility.
4. Apply current personal pursue filters.
5. Build the requirement-to-evidence map.
6. Score eight professional-fit parameters.
7. Apply mandatory-gap caps.
8. Assign confidence and fit verdict.
9. Assess strategic value separately.
10. Derive the application decision and tracker action.
11. Verify arithmetic, evidence traceability and non-conflation.

Never jump from title or keyword overlap directly to a score.
## 5. Vacancy classification
Extract:
`Organisation | Title | Vacancy ID | Track | Sector/lane | Grade/seniority | Contract | Duty station | Remote status | Travel | Deadline | Compensation | Source`

Use one track:
- `UN_IO` — UN system, formal multilateral organisations and development banks.
- `NGO_INGO` — NGOs, INGOs, foundations and humanitarian organisations.
- `COMMERCIAL` — private companies, consultancies, telecom, technology,
  financial institutions, start-ups and scale-ups.

Record unstated facts as `UNKNOWN`. Do not infer grade, sponsorship, remote
arrangement, salary, contract or work rights from norms or employer reputation.
## 6. Legal and procedural eligibility
Return `PASS`, `FAIL` or `UNKNOWN` for every applicable gate:
| Gate | Test |
|---|---|
| Nationality/local hire | Compare the exact restriction with repository-documented citizenship or residency. |
| Work authorisation | Verify existing rights when required. Explicit international eligibility plus sponsorship/support is `PASS` unless another restriction applies. |
| Degree/licence/clearance | Use `FAIL` only when explicitly non-waivable and clearly absent; otherwise use `UNKNOWN` or a mandatory evidence gap. |
| Eligible population | Reject roles restricted to students, recent graduates or another population User cannot enter. |
| Deadline | Use `FAIL` only when it has definitively passed. |

If any gate is `FAIL`, set `LEGAL_ELIGIBILITY = FAIL` and
`APPLICATION_DECISION = DO_NOT_PURSUE`. When a full JD exists, retain the fit
score to show professional compatibility. Cite the exact JD rule and repository
evidence. Set `TRACKER_WRITE = false`.

If a material gate is `UNKNOWN`, require confirmation, set the application
decision to `HOLD`, and block automatic tracker writing. Uncertainty is neither
eligibility nor ineligibility.
## 7. Personal pursue filters
These are current preferences, not evidence of professional fit. A vacancy-
specific instruction from User overrides a default. Always cite the trigger.
### 7.1 Default `DO_NOT_PURSUE`
- Duty station or mandatory regular presence in Ukraine. Do not trigger merely
  because Ukraine is one programme country.
- Role clearly below P-3 or a credible P-3-equivalent scope.
- National Officer, nationals-only or local-recruitment role unless explicitly
  requested, even if User is legally eligible.
- Volunteer, internship, traineeship, fellowship, JPO, unpaid or stipend-only.
- Zero meaningful functional overlap with current repository evidence.
- Primarily daily production coding as software, backend, frontend, full-stack,
  DevOps, ML or similar engineer. Do not trigger for engineering management,
  architecture, product, technical programme or transformation leadership.
- Gambling, betting, casino, adult entertainment, questionable speculative
  crypto/token activity, spyware/surveillance abuse, political influence
  operations, grey-market finance or a comparable material reputation risk.
- Stated compensation entirely below the applicable current floor:
  - Serbia permanent employment: EUR 3,000 gross/month;
  - EU/international remote permanent employment: EUR 70,000 gross/year;
  - consultancy/contract: USD or EUR 350/day;
  - UN/IO consultancy cross-check: USD 80,000 annualised or USD 6,500/month
    full-time equivalent.

Do not use a compensation floor when currency, gross/net basis, workload or
employment type makes the comparison unreliable; use confirmation instead.
### 7.2 `CONFIRM_WITH_GORAN`
- Compensation is ambiguous, crosses the applicable floor or appears close
  enough that gross/net basis or workload could change the result.
- Pure consultancy has no stated rate.
- Material relocation, travel, hardship, security, on-site or work-model terms
  are unclear or potentially undesirable.
- Role appears materially narrower than prior responsibility.
- Roster, talent pool or speculative pipeline rather than a funded vacancy.
- Role may be overwhelmingly sales/commission driven without clear strategic,
  technical or leadership ownership.
- Employer activity creates a possible, but not established, reputation risk.

If permanent-role compensation is simply unstated, add
`COMPENSATION_UNCONFIRMED` and assess strategic value as `UNKNOWN` or `MEDIUM`
from the remaining factors. Do not automatically block an otherwise credible
application. Do not assume that “competitive” means the floor is met.

Possible overqualification is not an automatic score reduction. Evaluate actual
scope in Parameter 3 and flag the retention/practical risk separately.

Return:
`PREFERENCE_DECISION = PURSUE | DO_NOT_PURSUE | CONFIRM_WITH_GORAN`

Preserve the professional-fit score even when the role is not pursued.
## 8. Requirement-to-evidence map
Map every mandatory requirement and the most decision-relevant desirable
requirements before scoring:
`ID | JD requirement | M/D/A | Criticality 1–3 | Exact JD wording | Repository evidence and section | DIRECT/ADJACENT/GAP/USER INPUT REQUIRED | Notes`
- `M` — explicit minimum or must-have; enters Parameter 1.
- `D` — explicit desirable/asset criterion.
- `A` — central accountability not stated as a selection criterion.

Accountabilities inform Parameters 2–4 and 7–8 but must not become invented
mandatory criteria.

Keep legal/procedural-only criteria, such as work authorisation and eligible
population, in the legal table; do not duplicate them in P1. A degree, licence
or clearance belongs in P1 only when it is also a professional selection
qualification, not merely a legal gate.
### 8.1 Evidence statuses
- `DIRECT` — explicit evidence at the required level, context and ownership.
- `ADJACENT` — specific transferable evidence, but not the exact requirement;
  state the difference.
- `GAP` — no defensible repository evidence.
- `USER INPUT REQUIRED` — repository is silent or ambiguous and User could
  confirm it; do not assume it.

Vacancy wording is not candidate evidence. Keyword presence without documented
application, depth or ownership is not `DIRECT`.
### 8.2 Criticality
- `3 — decisive`: explicit minimum, eligibility, or central screening criterion.
- `2 — important`: major responsibility or qualification.
- `1 — supporting`: secondary responsibility or desirable capability.

Separate unrelated requirements. Consolidate synonyms and semantic clusters so
one capability is not counted several times.
## 9. Professional-fit score
Use only these eight parameters. Add no bonus, penalty, upgrade or override
points. Cap every parameter at its maximum.

Parameter 1 measures mandatory coverage. Parameters 2–8 measure the quality,
depth, recency, scope and context of fit. The same requirement may inform P1
and its single most relevant quality parameter, but one fact must not earn
repeated points across several P2–P8 categories.
### P1 — Mandatory requirement coverage: 40
| Evidence | Factor |
|---|---:|
| DIRECT | 1.00 |
| ADJACENT | 0.50 |
| GAP | 0.00 |
| USER INPUT REQUIRED | 0.00 pending confirmation |
`P1 = round(40 × Σ(criticality × factor) ÷ Σ(criticality))`

If minimum requirements are not labelled, infer them conservatively from
minimum-qualification language, label the inference and cap confidence at
`MEDIUM`.
### P2 — Functional and technical fit: 15
- `13–15`: direct, deep and sufficiently recent evidence across central work.
- `10–12`: strong core overlap with limited adjacent elements.
- `7–9`: mixed direct and adjacent fit; material learning required.
- `4–6`: peripheral overlap.
- `0–3`: little or no functional overlap.
### P3 — Seniority and accountability fit: 10
Compare decision authority, organisational span, budget/P&L, people leadership,
geographic scope and delivery ownership—not title alone.
- `9–10`: scope and authority closely match.
- `7–8`: credible match with modest stretch or narrowing.
- `4–6`: notable level or accountability mismatch.
- `0–3`: major mismatch.
### P4 — Delivery, leadership and stakeholder fit: 10
Assess evidence of outcomes, team leadership, governance, cross-functional
delivery, executive/client/partner engagement and complexity.
- `9–10`: multiple direct examples at comparable complexity.
- `7–8`: strong evidence with one material context gap.
- `4–6`: partial or smaller-scale evidence.
- `0–3`: weak or absent evidence.
### P5 — Education and formal qualifications: 8
- `8`: all mandatory qualifications directly met.
- `6–7`: mandatory level met; minor specialisation/certification gap.
- `3–5`: adjacent qualification or material ambiguity.
- `0–2`: mandatory qualification absent.

Do not award professional experience as a degree unless the JD permits
equivalency.
If the JD states no education or formal-qualification criterion, award `8`,
label it `NO FORMAL QUALIFICATION CONSTRAINT`, and do not invent one.
### P6 — Language fit: 7
- `7`: all mandatory languages and levels directly evidenced.
- `5–6`: mandatory language met; desirable gap.
- `2–4`: adjacent or unconfirmed evidence.
- `0–1`: central mandatory language absent.

Never infer a language from nationality, geography or prior duty station.
If the JD states no language criterion, award `7` and label it
`NO LANGUAGE CONSTRAINT`.
### P7 — Sector, organisation and geography context: 5
- `5`: direct comparable context.
- `3–4`: strong adjacent context.
- `1–2`: limited transferability.
- `0`: no relevant context.

Employer attractiveness and preferred location do not belong here.
### P8 — Role-specific differentiators: 5
Score only explicit desirable or differentiating criteria not already rewarded:
- `5`: several direct, material differentiators.
- `3–4`: one strong or several adjacent differentiators.
- `1–2`: limited differentiating evidence.
- `0`: none evidenced.
### Arithmetic
`P1 (__/40) + P2 (__/15) + P3 (__/10) + P4 (__/10) + P5 (__/8) + P6 (__/7) + P7 (__/5) + P8 (__/5) = FIT_SCORE __/100`
## 10. Mandatory-gap caps
Apply the lowest applicable cap after raw arithmetic:
| Condition | Final-score cap |
|---|---:|
| No meaningful central functional overlap | 39 |
| Two or more distinct mandatory `GAP` rows of criticality 2–3 | 49 |
| Central mandatory language absent | 49 |
| Explicit non-waivable degree/licence/credential absent | 49 |
| One decisive mandatory `GAP` of criticality 3 | 64 |
| One important mandatory `GAP` of criticality 2 | 64 |

Do not count `USER INPUT REQUIRED` as a confirmed gap; cap confidence and set
the application decision to `HOLD` when it could materially change the result.
Adjacent evidence alone does not trigger a gap cap unless the exact requirement
is explicitly non-transferable.

Report raw score, cap trigger and final score.
## 11. Confidence
- `HIGH`: full JD; current repository; requirements clear; decisive evidence
  directly traceable; no material unresolved input.
- `MEDIUM`: full substantive JD but some ambiguity, inferred classification or
  non-decisive unconfirmed evidence.
- `LOW`: material JD truncation, repository uncertainty or unresolved decisive
  evidence.

Do not issue a final numerical score for an incomplete substantive JD. A
complete JD with a few ancillary unknowns may be scored at `MEDIUM`.
## 12. Fit verdict
| FIT_SCORE | FIT_VERDICT |
|---:|---|
| 85–100 | EXCELLENT PROFESSIONAL MATCH |
| 75–84 | STRONG PROFESSIONAL MATCH |
| 65–74 | CREDIBLE / SELECTIVE MATCH |
| 50–64 | BORDERLINE MATCH |
| 0–49 | WEAK MATCH |

The verdict describes evidence fit only. It is not the application decision.
## 13. Strategic value
Assess separately after scoring:
- compensation/economic rationality;
- employer reputation and stability;
- location, remote model, travel and relocation;
- career narrative and future positioning;
- learning, impact and decision authority;
- durability of contract and role.

Return:
- `HIGH`: materially advances several factors with no major unresolved downside.
- `MEDIUM`: worthwhile but mixed, uncertain or mainly tactical.
- `LOW`: limited upside, weak economics, reputational concern or poor practical fit.
- `UNKNOWN`: insufficient information for a responsible judgment.

Do not assign points. Strategic value may prioritise comparable vacancies but
must not change `FIT_SCORE`, cure a mandatory gap, override legal/preference
gates or lift a role across a fit threshold.
## 14. Application decision
Apply in this order:
1. Legal `FAIL` → `DO_NOT_PURSUE`.
2. Preference `DO_NOT_PURSUE` → `DO_NOT_PURSUE`.
3. Legal `UNKNOWN`, preference `CONFIRM_WITH_GORAN`, or decisive user input
   required → `HOLD`.
4. Fit 85–100 → `PRIORITY_APPLY`.
5. Fit 75–84 → `APPLY`.
6. Fit 65–74 → `SELECTIVE_APPLY`.
7. Fit below 65 → normally `DO_NOT_PURSUE`.

For fit 50–64, strategic value `HIGH` may support `HOLD` for networking or
human review, not an automatic application. Strategic value only breaks ties
within the same decision band.
## 15. Track calibration
### `UN_IO`
- Distinguish professional/international posts from National Officer and local
  recruitment.
- Treat stated grade, years, degree, language and nationality rules literally.
- Map competency-framework language to evidence without awarding keyword points.
- Evaluate fixed-term, temporary, consultancy, roster and staff contracts as
  different practical propositions.
### `NGO_INGO`
- Test mission/field context, donor compliance, safeguarding, grants, partnership
  and humanitarian/development experience only when the JD requires them.
- Do not treat corporate delivery as automatically equivalent to field or donor
  experience; use `ADJACENT` when transferability is defensible.
### `COMMERCIAL`
- Test business ownership, P&L/budget, product/platform responsibility, customer
  and partner influence, transformation outcomes and market context.
- Distinguish leadership/architecture from production coding and strategic
  commercial leadership from pure quota-carrying sales.
- Treat employer attractiveness, compensation and interview speculation only in
  preference/strategic layers, never as fit points.
## 16. Required report format
1. **Executive result** — the required output fields.
2. **Vacancy classification** — extracted metadata and track.
3. **Legal eligibility** — gate table with exact evidence.
4. **Preference filters** — pass/trigger and reason.
5. **Requirement-to-evidence map**.
6. **Scoring arithmetic** — eight parameter scores.
7. **Caps and confidence**.
8. **Strategic value** — concise factor assessment.
9. **Application decision** — rule applied.
10. **Tracker action** — action, destination and reason.
11. **Key strengths, gaps and user confirmations** — concise and traceable.

Use compact tables when the user asks for top-N comparison. Do not hide gaps
inside narrative.

Machine-readable summary:
```json
{
  "repository_version": "",
  "vacancy_id": "",
  "organisation": "",
  "title": "",
  "track": "UN_IO | NGO_INGO | COMMERCIAL",
  "fit_score_raw": 0,
  "fit_score_final": 0,
  "fit_verdict": "",
  "cap_applied": null,
  "legal_eligibility": "PASS | FAIL | UNKNOWN",
  "preference_decision": "PURSUE | DO_NOT_PURSUE | CONFIRM_WITH_GORAN",
  "strategic_value": "HIGH | MEDIUM | LOW | UNKNOWN",
  "application_decision": "PRIORITY_APPLY | APPLY | SELECTIVE_APPLY | HOLD | DO_NOT_PURSUE",
  "confidence": "HIGH | MEDIUM | LOW",
  "tracker_write": false,
  "flags": [],
  "confirmations_required": [],
  "evidence_sections": []
}
```
## 17. Tracker rules
Write only when explicitly requested or when an established workflow clearly
authorises automatic tracker updates. Default to `TRACKER_WRITE = false`.

Automatic writing requires:
- complete JD and final score;
- legal eligibility `PASS`;
- preference decision `PURSUE`;
- no decisive unresolved user input;
- application decision `PRIORITY_APPLY`, `APPLY` or `SELECTIVE_APPLY`;
- known tracker destination.

Use source-aware destinations:
- LinkedIn vacancies → `LINKEDIN-VACANCIES-TRACKER.txt`;
- non-LinkedIn vacancies → the configured or explicitly supplied tracker.

Never place a non-LinkedIn vacancy in the LinkedIn tracker merely because that
tracker exists.

Suggested summary columns:
`Priority# | Badge | Fit | Position | Company | Location | Work | Decision`

Badges:
- `🔴` 85–100
- `🟠` 75–84
- `🟡` 65–74
- `🟢` 50–64
- `🔵` 0–49
- `❌` do not pursue
- `⏸` hold
- `✅` applied

Deduplicate by organisation, title and vacancy ID; use deadline as an additional
check. Preserve unrelated entries on incremental updates. Keep an `APPLIED`
section at the top, active roles ranked by decision then fit, discarded roles
grouped by reason, and quick statistics when the tracker format supports them.

Generate summary rows from structured scoring records—not by copying or parsing
long numbered reports. When the user says a role was applied to, move that exact
role to `APPLIED`, mark `✅`, regenerate rankings and statistics, and preserve
its prior score and evidence record.

For tracker-only requests, return tracker status only; do not draft application
documents or strategy.
## 18. Rapid and batch triage
When only title/company/location snippets are available, use:
`RAPID_TRIAGE = LIKELY_EXCLUDE | FULL_JD_REQUIRED | PRIORITY_REVIEW`

Do not produce a numerical score or final compatibility verdict.
Rapid triage may run without loading the CV repository because it does not
assess professional fit. Use only explicit listing metadata and the filters in
this engine; do not infer candidate-specific evidence or legal eligibility.
- `LIKELY_EXCLUDE`: an unambiguous legal, seniority, pure-coding, location,
  compensation or reputation filter appears to trigger.
- `PRIORITY_REVIEW`: title/context suggests a plausible high-value lane and the
  full JD should be obtained first.
- `FULL_JD_REQUIRED`: evidence is insufficient in either direction.

Title-based exclusion is provisional when actual scope could change the result.
Require the full JD before final discard unless the restriction is unambiguous
and independently verifiable, such as an expired deadline or explicit
ineligible population.

For batches:
1. Deduplicate listings.
2. Apply rapid triage to snippets.
3. Obtain full JDs for survivors.
4. Run the complete engine independently for each vacancy.
5. Rank eligible roles by application decision, then fit score, then strategic
   value; never average these fields.
6. Update the correct tracker only when authorised.
## 19. Integrity and calibration rules
- Never invent evidence or convert plausible transferability into direct proof.
- Never score from title alone or keyword frequency.
- Never award intersection, location, prestige, sector or current-work bonuses.
- Never replace a cap with optimism about an employer's flexibility.
- Never score interview probability as professional compatibility.
- Never collapse legal, preference, fit and strategic value into one number.
- Never treat `UNKNOWN` as a pass or `USER INPUT REQUIRED` as confirmed.
- Never change candidate facts in the CV repository from this engine.
- Always preserve exact recurring figures and non-conflation controls from the
  repository.

Calibration checks:
1. Could another reviewer reproduce the score from the JD and cited repository?
2. Would the score stay the same if employer prestige and salary were hidden?
3. Is every mandatory criterion represented once in P1?
4. Are direct, adjacent, gap and user-input statuses defensible?
5. Were all applicable caps tested?
6. Does arithmetic sum to 100 before caps?
7. Is every non-score decision explained by its own rule?

If any answer is no, revise before issuing the result.
