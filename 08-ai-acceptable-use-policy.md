# AI Acceptable Use Policy
**Authority:** 45 CFR 164.308(a)(1)(ii)(C), (a)(5), (a)(6), (b)(1); 164.502(b), (e) | **Framework:** NIST AI RMF 1.0 | **Owner:** Privacy Officer | **Review:** Annual, or when an AI system is added

**Applies to:** All staff and contractors of Harborview Spine & Wellness (fictional), on clinic or personal devices, for any tool that generates, predicts, scores, or transcribes using AI. This includes AI features added to software the clinic already uses.

1. **Approved tools only.** Staff may use an AI system for clinic work only if it is listed in `07-ai-inventory.csv` as In use or Pilot and meets the conditions below.
2. **No PHI without a signed BAA.** PHI may not be entered into, recorded by, or uploaded to any AI system whose vendor has not signed a BAA. There are no exceptions.
3. **Removing the name is not enough.** Dates, photos, phone numbers, member IDs, and visit details can still identify a patient. When unsure, treat it as PHI.
4. **Minimum necessary.** Where PHI is allowed, enter only what the task needs.
5. **A person decides.** AI output is a draft. Staff check it before it reaches a chart, claim, patient, or payer. AI may not make a diagnosis, treatment, or coverage decision.
6. **Clinical notes.** Patients are told and must agree before a visit is recorded. The treating provider corrects and signs every AI-drafted note.
7. **Coding.** A biller confirms each AI-suggested code against the chart before the claim is sent.
8. **Fair treatment.** AI scores may not be used to give a patient a worse appointment, slower service, or less care.
9. **Patient-facing AI.** Chatbots and phone agents must say they are automated, give no medical advice, tell callers with an emergency to call 911, and offer a way to reach a person.
10. **Training.** Staff complete AI use training before access and every year after.
11. **Sanctions.** Violations follow the clinic sanctions policy.

## Allowed and prohibited

| Task | Public AI tool | Approved tool with signed BAA |
|---|---|---|
| General writing with no patient details | Only if approved in the inventory | Yes |
| Patient email or appeal letter with patient details | **No** | Yes, after staff review |
| Summarizing a chart, scan, or visit recording | **No** | Yes, after provider review |
| Marketing copy | Only if approved in the inventory | Yes, after provider review of health claims |
| Diagnosis or treatment decision | **No** | **No** |

## Requesting a new AI tool

| Step | Who | What |
|---|---|---|
| 1. Request | Any staff member | Tool, purpose, and data it would touch |
| 2. Screen | Privacy Officer | PHI involved, BAA status, minimum necessary |
| 3. Security check | IT Lead | Login and MFA, data storage and retention, whether the vendor trains on clinic data |
| 4. Score | Privacy Officer | Likelihood x Impact, using the scale in `01-scenario.md` |
| 5. Decide | Office Manager | Approve, pilot, or reject. High-risk tools also need provider agreement |
| 6. Record | Privacy Officer | Add to `07-ai-inventory.csv` with an owner and review date |

## Reporting a problem

Report PHI entered into an unapproved tool, or an AI error that reached a patient, chart, or claim, to the Privacy Officer **immediately**. Do not delete the conversation or output; it is evidence. The Incident Response and Breach Notification Policy in `04-policies.md` applies.

## Actions required at adoption

| System | Action | Owner |
|---|---|---|
| AI01 Public chatbot | Stop all use with PHI now; review past use for a possible breach | Privacy Officer |
| AI02 AI scribe | Pause pilot until BAA, patient consent, and provider sign-off are in place | Office Manager |
| AI03 Coding suggestions | Turn off until BAA is signed | Office Manager |
| AI05 Website chatbot | Limit to fixed answers and add a "no health details" notice, or get a BAA | Office Manager |
| AI07 Card and form reader | Stop PHI uploads until BAA is signed; enter details by hand | Office Manager |
| AI08 No-show prediction | Turn off scoring until BAA is signed | Office Manager |

## NIST AI RMF alignment

| Policy section | Subcategory |
|---|---|
| Whole policy | GOVERN 1.2 (trustworthy AI built into policy) |
| Rule 1; requesting a new tool | GOVERN 1.6 (AI inventory) |
| Owners and approval steps | GOVERN 2.1 (roles and responsibilities) |
| Rule 10 | GOVERN 2.2 (AI risk training) |
| Rule 2; security check | GOVERN 6.1 (third-party risk) |
| Rules 5, 6, 7 | MAP 3.5 (human oversight) |

Retain this policy and related records for 6 years (164.316(b)(2)).

**Note:** Clinic, systems, and findings are fictional. This is a portfolio sample, not legal advice.
