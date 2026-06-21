<p align="center">
  <img src="assets/nexshift-logo-full.png" alt="NexShift.AI" width="420"/>
</p>

<h1 align="center">NexEduConnect — The AI Education Counsellor</h1>
<p align="center"><b>Zero lead leakage: every lead worked end-to-end — segmented, course-matched, and seated in the webinar — from the second it lands.</b></p>
<p align="center"><i>Orchestrate. Automate. Accelerate.</i></p>

---

## 1. Overview

**The problem — you pay for the lead, then watch it go cold.** Coaches and institutes spend ₹50–100 per lead, 500+ a month, then leak almost all of them in follow-up. Counsellors can't call everyone, so 60–80% get one WhatsApp blast and then silence. A student with real intent at 11pm — *"Is this for me? Can I afford it?"* — gets no answer, and the intent dies within ~5 minutes. Two losses in one broken moment: **the student loses guidance, the coach loses money.**

**The leak is at every stage, not the top:**

| Stage | Count | Lost |
|---|---:|---|
| Leads | 500 | −350 never get a real follow-up |
| Reached | 150 | −55 no real qualification |
| Course matched | 95 | −25 weak webinar invite |
| Webinar registered | 70 | −40 no reminders → no-show |
| Attended | 30 | −18 no close, no handoff |
| **Enrolled** | **12** | ✓ the **2.4%** that made it |

≈₹50,000 spent to bring in those 500 leads — and **97.6% never enrol.** Not a top-of-funnel problem. A **follow-up** problem.

**What NexEduConnect does — we are the follow-up.** An AI *education counsellor* (not a chatbot) that works every lead the moment it lands: it **talks in 60 seconds** on voice or WhatsApp in the learner's language, **segments them live on the call** (goal, level, budget — by talking, not forms), **recommends the right course** from the catalogue honestly, **fills the webinar** (registers, reminds, nudges no-shows), and **closes and hands off** hot leads to a human. Configured to a coach's courses, batches and webinars in minutes — then it just runs.

Built on **NexShift.AI's own end-to-end platform** — from our **own cloud telephony** (SIP/DID) up to outcome + CRM sync — already in production recovering money for an NBFC across five languages. **Worked example: Saksham Learning.**

---

## 2. Idea, Tech Stack & Tools

### The intelligence — segmentation happens live, on the call
No forms, no pre-tagging. From *"Main Class 11 mein hoon, JEE ki taiyari kar raha hoon… par fees thodi zyada lag rahi hai"* the counsellor extracts **mid-sentence** → `Goal: JEE · Level: Class 11 · Lang: Hinglish · Budget: EMI-likely · Intent: warm`, and routes in the *same* conversation (hot → register + voice confirm; price-sensitive → surface EMI/scholarship; not-yet-ready → honest redirect, keep warm). WhatsApp runs the **full** counsellor — same brain, shared context — not just notifications. Persona: **"Aanya."**

### Architecture (high level)

```
Lead in (Facebook form / web / API)
        │
        ▼
 Channel + Workflow Orchestration ──► Voice AI (own SIP/DID telephony)
   • caller-ID rotation, jitter           │  STT → LLM (live segmentation) → TTS  (streaming, sub-2s)
   • smart Voice ⇄ WhatsApp fallback      │
   • next-best-action workflows           ├──► WhatsApp AI (full counsellor, same brain)
        │                                 │
        ▼                                 ▼
 Lead analysis (scoring/disposition) ──► Webinar register · remind · nudge ──► Human handoff + CRM sync
```

### Technology stack

| Layer | Tools |
|---|---|
| **LLM (self-hosted)** | **Gemma** open-weights — build `gemma-4-26b-a4b-it` — served on **vLLM**, **NVIDIA A10**, performance-optimized. *Data never leaves our cloud.* |
| **Speech-to-Text** | Sarvam *Saaras* (Indic languages), Deepgram *Nova-3* (English) — robust on code-mixed Hinglish |
| **Text-to-Speech** | Sarvam *Bulbul*, Azure Neural voices |
| **Telephony (our own)** | Own SIP & DID layer — caller-ID rotation, jitter control, sub-2s latency. **No Twilio/Exotel reseller in the middle.** LiveKit WebRTC |
| **Messaging** | WhatsApp Business API — full counsellor, language-switching mid-conversation |
| **Orchestration** | Channel + workflow orchestration, multi-tenant worker pool (keyed by `customer_id`), RabbitMQ/Celery, SmartQueueDispatcher |
| **Data / Outcome** | Supabase / PostgreSQL; scoring & disposition; webinar enrolment written back to CRM |
| **Compliance** | DPDP Act 2023 consent, PII minimization; self-hosted models keep learner data in-house |

**Latency:** end-to-end voice response tuned to **sub-2s** via streaming STT/TTS, vLLM optimization, and pre-fetch during ring.

---

## 3. Product Demo

| | Link |
|---|---|
| 🎥 **Product demo video** | **https://youtu.be/APV46cNZgkE** |
| 🌐 **Live registration (try it)** | **https://console-stage.nexshift.ai/register/saksham-knowledge-to-success** |

> The live link is the real "Saksham – Knowledge to Success" registration page. A new lead triggers the NexEduConnect counsellor flow: instant voice + WhatsApp, live segmentation, webinar registration, and human handoff.

---

## 4. AI Impact Statement

NexEduConnect uses conversational AI as an *education counsellor* that engages every incoming lead — qualifying and segmenting the learner live (goal, level, budget, intent), recommending the right course, registering them for the webinar, and handing hot leads to a human.

**What the AI does & models used.** Dialogue and live segmentation run on a **self-hosted Gemma open-weights LLM** (`gemma-4-26b-a4b-it`) served via **vLLM on an NVIDIA A10**, performance-tuned for sub-2s replies. Speech-to-text uses Sarvam *Saaras* (Indic) and Deepgram *Nova-3* (English); Sarvam *Bulbul* / Azure Neural handle speech. These were chosen for Indic-language depth, latency, cost — and because self-hosting keeps learner data inside our own cloud.

**Data provenance & licenses.** The counsellor is grounded only on the coach's own course/batch/webinar catalogue. Gemma is used under Google's open-weights license; speech vendors under their commercial APIs. No learner data trains any model; conversations are processed with **DPDP Act 2023** consent.

**Guardrails.** Recommendations are constrained to the real catalogue (honest course-fit, no fabricated claims); low confidence or hot intent triggers human handoff; PII is minimized; learners can opt out.

**Expected outcomes.** Higher webinar attendance and enrolment, multilingual 24/7 reach, and recovered ad spend — delivered safely, in-language, and with consent.

---

## 5. Value, Economics & GTM

**Who pays:** coaches & institutes running paid lead-gen (500+ leads/month, ₹20–30k ad spend/month). **Package ₹4–5k/month — pays for itself on a single recovered enrolment.**

**Proven unit economics:** ~₹30 average revenue/interaction · ~49% gross margin at scale · **2 weeks POC→production** · ₹15K POC fee (fast conversion).

**Illustrative outcomes (Saksham):** ₹8.42L recovered in 30 days · 23.6× return on ad spend · 28%→39% reply-to-promise lift from one Voice AI call.

**GTM:** land with a ₹15K POC; pre-built "FOR COACHES" workflows (e.g. *Increase webinar/demo attendance*) go live in ~5 minutes; expand across the catalogue. The same production engine (proven on NBFC collections in five languages) is tuned into a repeatable coaching workflow.

---

## 6. Team

Built by **Prasanna Padmanabhan** (Founder & CEO) and **Kishan** — the NexShift.AI team.

**NexShift.AI** (YNXT360 CORE LLP), Bengaluru — Voice · WhatsApp · Web counsellor with smart channel fallback, on our own cloud telephony.

**Contact:** nexshift.ai · +91 98453 64490 · Bengaluru, India

---

<p align="center"><sub>Built during AIBoomi Startup Weekend.</sub></p>
