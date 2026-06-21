## 4. AI Impact Statement

NexEduConnect uses conversational AI as an *education counsellor* that engages every incoming lead — qualifying and segmenting the learner live (goal, level, budget, intent), recommending the right course, registering them for the webinar, and handing hot leads to a human.

**What the AI does & models used.** Dialogue and live segmentation run on a **self-hosted Gemma open-weights LLM** (`gemma-4-26b-a4b-it`) served via **vLLM on an NVIDIA A10**, performance-tuned for sub-2s replies. Speech-to-text uses Sarvam *Saaras* (Indic) and Deepgram *Nova-3* (English); Sarvam *Bulbul* / Azure Neural handle speech. These were chosen for Indic-language depth, latency, cost — and because self-hosting keeps learner data inside our own cloud.

**Data provenance & licenses.** The counsellor is grounded only on the coach's own course/batch/webinar catalogue. Gemma is used under Google's open-weights license; speech vendors under their commercial APIs. No learner data trains any model; conversations are processed with **DPDP Act 2023** consent.

**Guardrails.** Recommendations are constrained to the real catalogue (honest course-fit, no fabricated claims); low confidence or hot intent triggers human handoff; PII is minimized; learners can opt out.

**Expected outcomes.** Higher webinar attendance and enrolment, multilingual 24/7 reach, and recovered ad spend — delivered safely, in-language, and with consent.

---

