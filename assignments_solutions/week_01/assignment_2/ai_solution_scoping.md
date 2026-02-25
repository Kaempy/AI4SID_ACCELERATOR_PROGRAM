# Assignment 2: AI Solution Scoping

**Instruction:** Participants are expected to come up with a problem statement detailing the prescribed AI solution to the problem and the success metrics to assess the solution.

This document provides: (1) a **problem statement**, (2) the **prescribed AI solution** to that problem, and (3) **success metrics** to assess the solution.

---

## 1. Problem Statement

**Sector:** Health  
**Title:** AI-assisted triage and appointment routing for Primary Health Centres (PHCs) in Nigeria

In many Nigerian Primary Health Centres (PHCs), especially in underserved states, patients arrive without prior triage. Staff have limited time and varying experience, so non-urgent cases often wait as long as urgent ones, while some urgent cases are not prioritised. This leads to longer wait times, poorer outcomes for time-sensitive conditions, and low satisfaction. Current approaches rely on manual questioning and ad hoc prioritisation; there is no standard, repeatable way to assign urgency or suggest referral to a higher facility. An MVP that helps classify presenting complaints by urgency and suggests “see first” vs “can wait”.

**Scope (MVP):** One or a few PHCs (or a single Local Government Area (LGA)); focus on common presenting symptoms (e.g. fever, cough, abdominal pain, headache, childhood illness); output is urgency level and simple routing suggestion, not diagnosis. All final decisions remain with the health worker.

---

## 2. Success Metrics to Assess the Solution

| Metric                                 | Target (MVP)                                                                 | How measured                                                          |
| -------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Triage agreement with nurse/supervisor | ≥ 80% agreement on urgency (urgent vs non-urgent)                            | Audit: compare AI suggestion vs nurse’s triage on same case           |
| Time to first triage decision          | Reduce average time to first decision by ≥ 20%                               | Before/after timing at pilot site                                     |
| User acceptability (staff)             | ≥ 70% of staff find it “useful” or “very useful”                             | Short survey (1–2 questions) after 2–4 weeks                          |
| Safe use                               | No increase in “urgent missed” (urgent case labelled non-urgent) vs baseline | Review of cases where AI said non-urgent but nurse upgraded to urgent |
| Feasibility for 12-week program        | Pilot running at 1 site with real (anonymised) triage data collected         | Checklist: deployment + data pipeline                                 |

Success is defined by helping staff prioritise better and faster, without replacing clinical judgment. “AI wrong, nurse right” should be captured and used to improve the tool in the next phase.

---

## 3. Prescribed AI Solution to the Problem

**Inputs**

- Structured triage form: chief complaint (e.g. from a fixed list or short free text), auto-generated ID number assigned to the patient (to ensure patient confidentiality), age group, sex, and a few yes/no questions (e.g. fever, difficulty breathing, pregnancy), quick questions (e.g. pain severity, nausea, vomiting etc.) and symptoms description. Optionally vital signs if available (temperature, pulse).
- Data can be collected via a simple form (e.g. Google Form, Microsoft Forms, or lightweight web app) and connected to hospital management information system (HMIS) for further processing.

**Outputs**

- **Urgency level:** e.g. “High / Medium / Low” or “See first / Routine / Can wait.”
- **Suggested action:** e.g. “Assess within 15 min” vs “Routine queue” vs “Consider referral if X.”
- **Short explanation (optional for MVP):** e.g. “Fever + child &lt;5” → higher urgency by protocol. Can be used to improve the model in the future.
- **First-aid suggestions (when allowed):** Based on symptoms, the AI can suggest routine first-aid actions (e.g. rest, hydration, simple positioning) only when a healthcare professional has reviewed and explicitly allows it—never as a substitute for clinical assessment.

**Model / approach**

- **MVP:** Rule-based or simple ML (e.g. decision tree or small classifier) trained or configured from existing triage guidelines (e.g. WHO/IMCI-inspired rules, or state-specific protocols). No need for a large LLM in v1; keeps deployment simple and interpretable.
- **Later:** If data allow, add a small classifier (e.g. symptom codes → urgency) or a compact model fine-tuned on local triage outcomes; LLM only if needed for free-text and with strong human oversight.

**Integration**

- Tool sits **before** or **alongside** the nurse’s decision: staff enter a few fields → system suggests urgency and routing → nurse confirms or overrides. No automatic change to queue without staff action.
- Can be offline-capable (e.g. mobile app or lightweight web app) for low-connectivity PHCs.

**Human oversight**

- Nurse or designated staff always makes the final triage and routing decision.
- All “override” cases (e.g. AI said Low, nurse chose High) logged for review and future model improvement.

**Responsible AI use, risk, robustness and explainability**

- **Responsible AI use:** The system is designed to support, not replace, health workers; data use and consent follow local and institutional policy; and recommendations stay within agreed triage/first-aid scope.
- **AI x-risk scoped:** Risks are bounded to the triage/first-aid use case (no diagnosis, no treatment decisions). Existential or systemic AI risks are mitigated by keeping the system narrow, human-in-the-loop, and non-autonomous for critical decisions.
- **AI robustness:** The system is designed to resist factors that could reduce quality and trust—e.g. input manipulation, prompt-style gaming, or inconsistent form entries. Measures include: fixed/structured inputs where possible, validation rules, logging of inputs and overrides, and regular review so that manipulation or drift can be detected and corrected.
- **Explainable AI:** The system provides a short, clear reason for its suggestion (e.g. “Fever + child &lt;5” → higher urgency by protocol). This supports trust, allows staff to verify and override when needed, and makes it easier to audit and improve the model.

---

_Last updated: Feb 2026_
