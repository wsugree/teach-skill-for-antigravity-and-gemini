<p align="center">
  <img src="assets/logo.png" alt="Teach Skill Logo" width="128" />
</p>

<h1 align="center">Teach Skill (<code>teach-skill</code>) v2.0</h1>

<p align="center">
  <strong>Turn any folder into an evidence-based, persistent AI classroom for Google Antigravity.</strong><br/>
  Diagnostic Micro-Challenge (Real ZPD) • Modality-Matched Lean Lessons • Gatekept Constructed-Response &amp; Socratic Feedback • Co-Created Reference Skeletons • Spaced Repetition &amp; Interleaving • Primary-Source Visual Integrity
</p>

---

## Why Teach Skill v2.0?

Ordinary AI chat — and even over-engineered "media-factory" tutors — fail at *actual learning*:
- Stacking text + photos + animation + audio in one page triggers **Cognitive Overload** and an **Illusion of Competence** (Cognitive Load Theory & Mayer's Redundancy Principle).
- Self-reported skill levels suffer from **Dunning-Kruger bias**, breaking ZPD from Lesson 1.
- Instant "Show Answer" buttons and multiple-choice checks measure **recognition**, not **transfer**.
- Pre-filled AI cheat sheets steal the **Generation Effect** from the learner.
- Linear lesson progression loses earlier concepts to the **Forgetting Curve**.

**Teach Skill v2.0** builds a **classroom, not a media factory** — keeping the rock-solid **offline-first** file architecture while adding intentional **desirable difficulty** so the learner's brain does the heavy lifting.

---

## Key Features (v2.0 Evidence-Based Architecture)

- **Two Operating Modes (`learner` / `educator`):**
  - **`learner` (default):** Diagnostic → lean lesson → constructed-response gate → spaced & interleaved review queue. Slides, E-Books, and out-of-class podcasts are generated only on explicit request.
  - **`educator`:** Produces classroom lessons and 16:9 presentation decks while enforcing every pedagogy and visual-integrity rule.
- **Diagnostic Micro-Challenge (Real ZPD, No Self-Report):** Before designing the curriculum, `/teach` runs 3–5 short typed diagnostic items to measure real baseline skill, surface prior misconceptions, and anchor the starting Zone of Proximal Development (ZPD) in `MISSION.md`.
- **Flexible Source Control (`sources/` + `RESOURCES.md`):** Choose between **3 Source Modes**:
  - **`auto`:** AI searches and vets official docs, museums, and primary guides.
  - **`user-only` (AI Search OFF):** Uses strictly your files in `sources/` (PDFs, e-books, papers, notes) and supplied URLs/YouTube links.
  - **`hybrid`:** Treats your `sources/` as primary ground truth and supplements with clearly labeled vetted web sources.
- **Modality-Matched Lean Lessons (`lessons/NN-<slug>.html`):** Chooses **one** primary visual channel per concept based on content nature (step-through SVG for mechanisms, verified primary-source photo with non-obstructing callout pins for physical objects, static diagram/table for abstract rules) — never stacking redundant media. Audio podcasts are separated into `review/` as an optional **out-of-class review mode** unlocked after passing the gate.
- **Gatekept Constructed-Response & Socratic Feedback:** Before unlocking the next lesson, the learner must type a **Feynman explanation** in their own words (≥ 3 sentences) and submit a **transfer task / hands-on drill result**. Self-check rubrics stay locked until a typed attempt is entered, and the tutor uses Socratic questioning in chat until mastery is proven.
- **Co-Created Reference Skeletons (`reference/<topic>.html`):** Following the **Generation Effect**, `/teach` generates only the table/glossary skeleton with blank learner cells. After passing the gate, the learner fills in their own summaries and the tutor verifies accuracy and formats them (`learner-authored` / `tutor-corrected`).
- **Spaced Repetition & Interleaving (`learning-records/review-queue.md`):** Schedules mastered items on **Day 1, 3, 7, 21** intervals, runs due retrieval checks at the start of every session, and mixes **1–2 interleaved questions from earlier lessons** into every new lesson.
- **Strict Visual Integrity (Zero AI Hallucination in Factual Content):**
  - **Factual, scientific, technical, and historical content** uses **primary-source photos or SVG diagrams ONLY** (downloaded offline to `assets/`, visually verified via `read_file`, with 2-part teaching captions & attribution).
  - **AI-generated images** are strictly forbidden for factual depictions — allowed only as metaphorical/decorative art with a mandatory visible label (`"AI-generated illustration — not a factual depiction"`).
- **Projector-Ready 16:9 Slide Decks (`slides/*.html`, on request / `educator` mode):** PowerDeck Cobalt-Blue & Clean White theme with full-viewport proportional auto-scaling (`fitDeck()`), non-obstructing callout pins, active retrieval prompt slides, `F` fullscreen, `N` speaker notes, `O` overview, 16:9 PDF export, and headless browser Visual QA.

---

## Classroom Workspace Layout

```text
my-learning-folder/
├── index.html                  # Classroom Hub (Unit N -> Lesson N.1, N.2... + gate status)
├── MISSION.md                  # Goal, Mode, Source Mode, diagnostic baseline & starting ZPD
├── RESOURCES.md                # Vetted primary sources & verified visual credits
├── NOTES.md                    # Tutor scratchpad: pace, style & recurring sticking points
├── sources/                    # User-uploaded references (PDFs, e-books, papers, links)
├── assets/                     # Local verified primary-source images (offline-safe)
├── lessons/
│   ├── 01-foundations.html     # Lean modality-matched lesson + interleaved check + mastery gate
│   └── 02-next-concept.html
├── reference/
│   └── cheat-sheet.html        # Co-created skeleton (learner fills, tutor verifies)
├── review/                     # Out-of-class review mode (optional audio podcast, retrieval decks)
├── slides/                     # Optional 16:9 presentation decks (educator mode / on request)
├── ebook/                      # Optional post-mastery compiled PDF e-book
└── learning-records/
    ├── 001-foundations.md      # Verbatim mastery evidence, misconceptions cleared & next ZPD
    └── review-queue.md         # Spaced-repetition schedule (Day 1, 3, 7, 21) + interleaving pool
```

---

## Quick Setup (Google Antigravity)

Clone this repository into your Antigravity global plugins directory:

### Windows (PowerShell)
```powershell
git clone https://github.com/wsugree/teach-skill-for-antigravity-and-gemini.git "$env:USERPROFILE\.gemini\config\plugins\teach-skill"
```

### macOS / Linux
```bash
git clone https://github.com/wsugree/teach-skill-for-antigravity-and-gemini.git ~/.gemini/config/plugins/teach-skill
```

Antigravity discovers `teach-skill` automatically on your next turn. Manage it anytime under **Customizations → Plugins**.

---

## How to Use

1. **Create a dedicated empty folder** for your topic:
   ```bash
   mkdir learn-photography && cd learn-photography
   ```
2. **Start your mission** in Antigravity:
   ```text
   /teach I want to learn the science and mechanics of DSLR photography
   ```
3. **Complete the 3–5 item diagnostic micro-challenge** so your tutor measures your real starting ZPD.
4. **Study Lesson 1, pass the Constructed-Response Gate in chat, and fill your Reference Skeleton.**
5. **Resume days later:** Re-open the folder and run `/teach` — your tutor runs today's due items from `learning-records/review-queue.md` before unlocking the next lesson.

### Audio Review Voice Tip (Thai & Non-English Languages)
When using the optional out-of-class Audio Review Player (`review/` or E-Book review tab), it uses your browser's Web Speech API (`speechSynthesis`) with automatic language voice matching:
- **Fastest on Windows:** Open `.html` files in **Microsoft Edge**, which includes built-in natural voices for Thai (`Microsoft Premwadee` & `Microsoft Niwat`) and dozens of other languages.
- **For Chrome on Windows:** Install your language's voice pack via **Settings → Time & language → Speech → Manage voices → Add voices**, then restart Chrome.

---

## Inspiration & License

Inspired by stateful personal tutoring workflows and grounded in Cognitive Load Theory, Mayer's Multimedia Learning Principles, Retrieval Practice, the Generation Effect, and Spaced Repetition. Licensed under the [MIT License](LICENSE).
