# Changelog

## 2026-11-27: scheduling around work

- Intake now asks for the user's current work schedule and interview availability.
- New behavior: check proposed interview times against shift, travel time and a buffer; draft (never send) replies offering workable windows; day-of logistics plan. Mirrored in the paid skill v0.3.3.

## 0.3.1 — 2026-10-29

- Moved the installable skill package out of this public repository; it is now distributed as a paid download (GitHub Sponsors tier and the Agensi marketplace). The prompt, docs, demo and templates here remain free under CC BY-NC 4.0, and the 0.3.0 rule and documentation fixes stay in place.

## 0.3.0 draft — 2026-10-29

- Added `skill/job-housing-agent/`: the workflow packaged as an installable agent skill (`SKILL.md` with name/description frontmatter, mode router, hard rules, conversational intake) plus reference copies of the function contracts, corrections, demo, acceptance cases, and templates.
- No scripts, hooks, or network calls in the skill.
- Behavior deltas vs the 0.2.0 prompt: adds a privacy hard rule (never ask for passwords, MFA codes or government IDs); states that submission stays manual even on explicit request; adds an agent rule against copying or exporting the skill's own files, separate from the CC BY-NC 4.0 license. All other 0.2.0 rules are carried over, including the experience-first-only pay filter, the no-schedules-from-instructions rule, and the four delivery states.
- Intake now asks which job and housing sources to search, and scans with no configured sources report as blocked (prompt and skill). User files are created only when missing and never overwritten. Demo profile now states the reconciliation duty its examples use. Skill carries author and source attribution.
- Skill reference copies are trimmed of owner-specific context (historical pay numbers, project-history notes, private source codes). `docs/` remains the maintained source; `.gitattributes` keeps `skill/` files LF.

## 0.2.0 — 2026-10-01

- Contributor terms grant the owner commercial rights; inquiry and private-report route by email (novardlee@gmail.com) or the owner's GitHub profile.
- Prompt label aligned to v0.2.0; publication plan marks completed steps.

- First public release under CC BY-NC 4.0 (`LICENSE` added).
- Replaced reviewer-specific wording in public docs with neutral peer-review wording.
- Removed pre-publication "license not selected" notes.

## 0.1.4 draft — 2026-10-01

- Completed Codex independent instruction review after Claude review; no live runtime certification implied.
- Labeled the broader 18 as mixed opportunity/invitation/discussion records, not 18 interview invitations. Conservative 15 opportunities and two recorded offers remain unchanged.
- Closed the application-preparation ambiguity: potentially submitting transitions remain manual even with correct answers and resume.
- Fixed full-package loading guidance and separated live profile-edit/upload permissions.
- Expanded the service-first profitability experiment and left a local handoff for Claude; no claim of delivery to Claude.
- Rebuilt the public ZIP after structural verification. Publication remains on hold.

## 0.1.3 draft — 2026-10-01

- Reconciled Claude's peer review with package and selected original evidence; no claim of joint approval of the revised candidate.
- Replaced the public detailed outcome ledger with aggregate counts; retained detailed evidence privately. Clarified conservative 15 versus broader 18 invitation/opportunity conventions and the two offer evidence levels.
- Added conversational onboarding and a five-minute quick start.
- Corrected repeated-submission/selection-skipping flow guidance, invitation status/deadline handling, credential wording, career threshold tradeoffs, and housing move-in-cash requirements.
- Synchronized prompt version and commercial wording. Publication remains on hold; live integrations and original offer letters were not independently verified.

## 0.1.2 draft — 2026-10-01

- Added an anonymized results case study and ledger: 15 distinct recorded interview opportunities, two recorded offer outcomes, and explicit exclusions/evidence levels.
- Made career evaluation and Indeed/ZipRecruiter profile building explicit functions following the owner's clarifications.
- Preserved distinctions between invitations/attendance, written-offer records/user-reported verbal offers, and agent support/causal attribution.
- Publication remains held for Claude's review. Original source records were read; no live employer messages or letters independently authenticated.

## 0.1.1 draft — 2026-10-01

- Added a fictional end-to-end demonstration with explicit invitation detection.
- Prepared a bounded paid setup/customization offer with pricing and contact decisions left for the owner.
- Prepared the candidate publication plan for `novardlee/job-housing-agent` using the connected account identity.
- No external publication, customer outreach, bookings, or payments performed.

## 0.1.0 — 2026-10-01

- Consolidated the owner's separate job/interview/housing project into one public agent instruction package.
- Preserved read-first discipline, truthful canonical facts, per-role tailoring, pay rules, application handoff boundaries, deduplication, and job-linked housing.
- Made invitation detection an explicit function separate from interview preparation and employer-reply watching, following the owner's clarification.
- Added source/evidence boundary, categorized corrections, configuration templates, output contracts, evaluation cases, and funding brief.
- Kept original private files unchanged. No live inbox checks, message sends, schedule changes, application submissions, or GitHub publication performed.
