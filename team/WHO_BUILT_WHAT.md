# DentAi: Who built what

Team of 4, equal share: 25% each. No lead.

| Member | Agents | Other parts |
|---|---|---|
| **Ghandour** (25%) | Router, Evaluator | Multi-LLM routing, Free mode (local model), caching, API, web app UI, live demo |
| **Ibrahim** (25%) | Booking, Triage, Chat | Orchestrator, calendar |
| **Nutesh** (25%) | Info, Planner | RAG (document search), safety guardrails, Part 2 (responsible AI and governance) |
| **Mohannad** (25%) | Canvas, Strategist, Roadmap, Summary | Clinic plan page, evaluation |

Why it is split this way: the Chat agent sits next to the orchestrator, so it goes to Ibrahim. The Staff summary agent feeds the clinic side, so it goes to Mohannad with the Clinic plan. The web app UI sits on top of the API, so it goes to Ghandour, who also runs the demo.

---

# Meeting script (about 3 minutes)

**What DentAi is.**
DentAi is an AI receptionist for a dental clinic. It answers patients 24/7 in English and French. It gives prices, hours and insurance answers from the clinic's own documents, books and cancels appointments, spots emergencies and tells the patient what to do, and hands over to a human when asked. Staff get a summary of each conversation, and the clinic owner gets a digital transformation plan. It runs free on a local model, or on Gemini in the cloud for a few cents.

**How we built it.**
A Router agent reads each message and sends it to the right specialist agent: Info, Booking, Triage or Chat. An Evaluator checks answers before they go out, and guardrails block unsafe requests. Answers come from the clinic's documents (RAG), not from memory. A Python API runs it all and a web app is the front end. We have over 400 automated tests.

**What each of us does now.**
- **Ghandour:** routing, Free mode, API, web app. Runs the live demo.
- **Ibrahim:** Booking, Triage and Chat agents, the orchestrator, the calendar. Shows a booking and an emergency in the demo.
- **Nutesh:** Info and Planner agents, RAG, safety, Part 2. Shows a price question and the prompt injection being blocked.
- **Mohannad:** Canvas, Strategist, Roadmap and Summary agents, Clinic plan, evaluation. Shows the staff summary and the clinic plan.

**Before the presentation, everyone:**
1. Read your part in the report and be ready to explain it in 2 minutes, with no slides.
2. Run your demo scenario once yourself and know what to say if it is slow.
3. Prepare one likely question about your part and the answer.
