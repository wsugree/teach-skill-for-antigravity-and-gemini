# Offline HTML Templates for `/teach`

Use these self-contained templates when generating `lessons/NN-<slug>.html` and `reference/<topic>.html`.

**Rules:**
- **Zero external dependencies:** Never add CDN `<script src="http...">`, `<link rel="stylesheet" href="http...">`, or remote fonts. Everything must work offline via `file://`.
- **Match learner language:** Translate headings, buttons, and labels to the learner's language (e.g., Thai or English).
- **Keep lessons bite-sized:** Target 5–10 minutes of active study per lesson file.

**Pedagogy overrides (SKILL.md wins over any template detail):**
- **One modality-matched visual channel per concept.** Section 1.5 offers an SVG animation slot *or* a photo/diagram slot — keep only the one that fits the content; delete the rest.
- **No podcast/audio inside lesson pages.** The Web Speech podcast engine in this file is reused only in `review/` pages and the E-Book's review tab, unlocked after the lesson gate.
- **The lesson ends with the Constructed-Response Gate** (typed own-words explanation + transfer task, brought to chat for Socratic feedback). Reveal content stays locked until a minimum-length typed attempt exists. Multiple choice is a warm-up only.
- **Every lesson includes interleaved questions from earlier lessons.**
- **Reference sheets are skeletons** the learner fills in; never pre-fill learner cells.
- **No AI-generated images for factual/scientific/technical/historical content.** Use primary-source photos or SVG diagrams; AI art is only for labeled metaphorical decoration.

---

## 1. Lesson Template (`lessons/NN-<slug>.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lesson NN — Title</title>
  <style>
    :root {
      --bg: #ffffff;
      --surface: #f5f5f7;
      --border: rgba(0, 0, 0, 0.08);
      --text: #1d1d1f;
      --muted: #6e6e73;
      --accent: #0071e3;
      --accent-soft: #eef6ff;
      --ok: #1a7f37;
      --ok-soft: #dafbe1;
      --warn: #9a6700;
      --warn-soft: #fff8c5;
      --code-bg: #f0f3f6;
      --radius: 18px;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0d1117;
        --surface: #161b22;
        --border: #30363d;
        --text: #e6edf3;
        --muted: #8b949e;
        --accent: #58a6ff;
        --accent-soft: #13233a;
        --ok: #3fb950;
        --ok-soft: #12261e;
        --warn: #d29922;
        --warn-soft: #2b2111;
        --code-bg: #1c2128;
      }
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 2rem 1.25rem 4.5rem;
      background: var(--bg);
      color: var(--text);
      font-family: "Noto Sans Thai", "Sarabun", "Leelawadee UI", "Segoe UI", system-ui, -apple-system, sans-serif;
      font-size: 1.04rem;
      line-height: 1.8;
      -webkit-font-smoothing: antialiased;
    }
    main { max-width: 780px; margin: 0 auto; }
    header {
      border-bottom: 1px solid var(--border);
      padding-bottom: 1.35rem;
      margin-bottom: 2.2rem;
    }
    .meta {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem 1rem;
      font-size: 0.875rem;
      color: var(--muted);
      margin-bottom: 0.6rem;
    }
    .badge {
      background: var(--accent-soft);
      color: var(--accent);
      padding: 0.18rem 0.7rem;
      border-radius: 999px;
      font-weight: 700;
    }
    h1 { margin: 0.25rem 0 0.6rem; font-size: 1.95rem; line-height: 1.32; letter-spacing: -0.015em; }
    h2 { margin-top: 2.25rem; font-size: 1.35rem; line-height: 1.4; letter-spacing: -0.01em; }
    table { width: 100%; border-collapse: separate; border-spacing: 0; margin: 1.25rem 0; font-size: 0.95rem; border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; }
    th, td { border-bottom: 1px solid var(--border); padding: 0.75rem 0.9rem; text-align: left; vertical-align: top; }
    tr:last-child td { border-bottom: none; }
    th { background: var(--surface); font-weight: 700; }
    tbody tr:nth-child(even) { background: rgba(127, 127, 127, 0.04); }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.15rem 1.25rem;
      margin: 1.15rem 0;
    }
    .callout {
      border-left: 4px solid var(--accent);
      background: var(--accent-soft);
      padding: 0.9rem 1.1rem;
      border-radius: 0 var(--radius) var(--radius) 0;
      margin: 1.15rem 0;
    }
    pre {
      background: var(--code-bg);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1rem;
      overflow-x: auto;
      font-size: 0.9rem;
    }
    code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 0.9em;
    }
    .quiz-item { margin-bottom: 1.25rem; }
    .quiz-options { display: grid; gap: 0.5rem; margin-top: 0.6rem; }
    button.choice, button.reveal-btn {
      text-align: left;
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.65rem 0.9rem;
      cursor: pointer;
      font-size: 0.95rem;
    }
    button.choice:hover, button.reveal-btn:hover { border-color: var(--accent); }
    button.choice.correct { background: var(--ok-soft); border-color: var(--ok); }
    button.choice.wrong { background: var(--warn-soft); border-color: var(--warn); }
    .feedback { margin-top: 0.5rem; font-size: 0.92rem; display: none; }
    .feedback.show { display: block; }
    .sources { font-size: 0.9rem; color: var(--muted); }
    figure.lesson-figure {
      margin: 1.25rem 0;
      padding: 0.85rem;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
    }
    figure.lesson-figure img {
      display: block;
      max-width: 100%;
      height: auto;
      margin: 0 auto;
      border-radius: 6px;
    }
    figure.lesson-figure figcaption {
      margin-top: 0.65rem;
      font-size: 0.86rem;
      color: var(--muted);
      line-height: 1.5;
    }
    .anim-stage {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1rem;
      margin: 1.25rem 0;
      text-align: center;
    }
    .anim-controls, .podcast-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      align-items: center;
      margin-top: 0.75rem;
    }
    .podcast-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.1rem 1.25rem;
      margin: 1.25rem 0;
    }
    .podcast-line {
      padding: 0.45rem 0.65rem;
      border-radius: 6px;
      margin: 0.35rem 0;
      font-size: 0.93rem;
      transition: background 0.2s ease;
    }
    .podcast-line.speaking {
      background: var(--accent-soft);
      border-left: 3px solid var(--accent);
    }
    .lesson-nav {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.5rem;
      padding: 0.75rem 1rem;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      margin: 1.5rem 0;
      font-size: 0.92rem;
    }
    .lesson-nav a { text-decoration: none; font-weight: 600; }
    .lesson-nav a:hover { text-decoration: underline; }
    .ui-icon { width: 16px; height: 16px; stroke: currentColor; stroke-width: 1.8; fill: none; stroke-linecap: round; stroke-linejoin: round; vertical-align: -3px; margin-right: 5px; display: inline-block; }
    a { color: var(--accent); }
  </style>
</head>
<body>
  <main>
    <header>
      <div class="course-eyebrow" style="font-size:0.85rem;font-weight:600;color:var(--accent);margin-bottom:0.35rem;">Course: <!-- Course Title from MISSION.md --></div>
      <div class="meta">
        <span class="badge">Lesson NN</span>
        <span>~8 min</span>
        <span>Goal: <!-- tie to MISSION.md --></span>
      </div>
      <h1>Lesson Title</h1>
      <p>One-sentence mental model of what the learner will be able to do after this lesson.</p>
    </header>

    <section>
      <h2>1. Core Mental Model</h2>
      <p>Explain the concept concisely with a concrete analogy or visual diagram.</p>
      <div class="callout">
        <strong>Key Rule:</strong> State the one invariant worth memorizing.
      </div>
      <!-- Optional verified visual downloaded to ../assets/ -->
      <figure class="lesson-figure">
        <img src="../assets/example-image.jpg" alt="Descriptive alt text" />
        <figcaption>
          <p><strong>What to notice:</strong> Explain in 2–3 clear sentences what the learner should observe in this image and how it proves the lesson's core concept.</p>
          <p class="credit"><strong>Title / Subject</strong> — Creator (Year). License: Public Domain / CC BY-SA. Source: <a href="https://commons.wikimedia.org/" target="_blank" rel="noopener noreferrer">Wikimedia Commons / Museum</a></p>
        </figcaption>
      </figure>
      <pre><code>// Minimal, realistic example</code></pre>
    </section>

    <!-- MODALITY-MATCHED VISUAL: keep EITHER this step-through animation (for mechanisms/processes)
         OR the verified figure above (for spatial objects/evidence) — never both for the same concept.
         Do NOT add a podcast here; audio review lives in review/ after the gate is passed. -->
    <section>
      <h2>1.5 Step-Through Mechanism (only if the concept is a process)</h2>
      <div class="anim-stage">
        <!-- Lightweight inline SVG + CSS/JS step-through animation -->
        <svg viewBox="0 0 600 180" width="100%" aria-label="Concept Animation">
          <rect x="20" y="30" width="560" height="120" rx="12" fill="none" stroke="currentColor" stroke-opacity="0.25" />
          <circle id="anim-dot" cx="80" cy="90" r="14" fill="var(--accent)" />
        </svg>
        <div class="anim-controls">
          <button class="reveal-btn" type="button" id="anim-step-btn">Next Step</button>
          <span id="anim-caption" class="muted">Step 1: Describe what happens here.</span>
        </div>
      </div>
    </section>

    <section>
      <h2>2. Interleaved Warm-Up (Previous + New)</h2>
      <!-- Mix 1-2 questions from earlier lessons with 1 from this lesson. Warm-up only — NEVER the unlock gate. -->
      <div class="card quiz-item" data-answer="b">
        <p><strong>Q1 (From earlier lesson):</strong> Retrieval question connecting a prior concept to today's topic.</p>
        <div class="quiz-options">
          <button class="choice" data-choice="a" type="button">A) Plausible distractor</button>
          <button class="choice" data-choice="b" type="button">B) Correct reasoning</button>
          <button class="choice" data-choice="c" type="button">C) Common misconception</button>
        </div>
        <div class="feedback" data-feedback></div>
      </div>
    </section>

    <section>
      <h2>3. Mastery Gate: Constructed Response &amp; Transfer (Required to Unlock Next Lesson)</h2>
      <div class="card gate-box">
        <p><strong>Part A — Feynman Explanation (in your own words, ≥ 3 sentences):</strong> Explain this lesson's core mental model as if teaching a friend who has never heard of it.</p>
        <textarea id="gate-feynman" rows="4" style="width:100%;padding:0.75rem;border-radius:8px;border:1px solid var(--border);background:var(--bg);color:var(--text);font:inherit;" placeholder="Type your own explanation here before unlocking self-check notes or submitting to chat..."></textarea>

        <p style="margin-top:1rem;"><strong>Part B — Transfer / Hands-On Drill:</strong> Apply the concept to this new scenario (not shown above) and record your result:</p>
        <textarea id="gate-transfer" rows="3" style="width:100%;padding:0.75rem;border-radius:8px;border:1px solid var(--border);background:var(--bg);color:var(--text);font:inherit;" placeholder="Write your prediction, solution, or real drill output here..."></textarea>

        <div style="display:flex;flex-wrap:wrap;gap:0.6rem;margin-top:0.8rem;align-items:center;">
          <button class="reveal-btn" type="button" id="gate-copy-btn">Copy Response for Chat Feedback</button>
          <button class="reveal-btn" type="button" id="gate-check-btn" disabled title="Type at least 40 characters in Part A first">Unlock Self-Check Rubric (type attempt first)</button>
          <span id="gate-status" class="muted" style="font-size:0.85rem;">Bring your response to chat for Socratic feedback to unlock the next lesson.</span>
        </div>
        <div id="gate-rubric" class="feedback">
          <p><strong>Self-Check Rubric (compare with your own answer):</strong> Did you mention (1) the core invariant, (2) why the naive approach fails, and (3) how it applies to the transfer case? Now paste your answer in chat for Socratic verification.</p>
        </div>
      </div>
    </section>

    <footer class="sources">
      <h2>Sources (from RESOURCES.md)</h2>
      <ul>
        <li><a href="https://example.com" target="_blank" rel="noopener noreferrer">Official Documentation Title</a> — Section used</li>
      </ul>
    </footer>

    <nav class="lesson-nav" aria-label="Lesson navigation">
      <a href="01-previous.html"><svg class="ui-icon" viewBox="0 0 24 24" style="margin-right:3px;"><polyline points="15 18 9 12 15 6"/></svg>Previous Lesson</a>
      <span>
        <a href="../reference/cheat-sheet.html">Quick Reference</a> •
        <a href="../ebook/topic-ebook.html">E-Book</a>
      </span>
      <a href="03-next.html">Next Lesson<svg class="ui-icon" viewBox="0 0 24 24" style="margin-right:0;margin-left:3px;"><polyline points="9 18 15 12 9 6"/></svg></a>
    </nav>
  </main>

  <script>
    document.querySelectorAll('.quiz-item').forEach((item) => {
      const correct = item.dataset.answer;
      const feedback = item.querySelector('[data-feedback]');
      item.querySelectorAll('button.choice').forEach((btn) => {
        btn.addEventListener('click', () => {
          item.querySelectorAll('button.choice').forEach((b) => b.classList.remove('correct', 'wrong'));
          const isRight = btn.dataset.choice === correct;
          btn.classList.add(isRight ? 'correct' : 'wrong');
          feedback.textContent = isRight
            ? 'Correct! Move on to the drill or ask in chat if anything still feels fuzzy.'
            : 'Not quite — re-check the Key Rule above and try another option.';
          feedback.classList.add('show');
        });
      });
    });

    // Gatekept Constructed-Response unlock (no instant reveal without typed attempt)
    const feynmanEl = document.getElementById('gate-feynman');
    const transferEl = document.getElementById('gate-transfer');
    const checkBtn = document.getElementById('gate-check-btn');
    const copyBtn = document.getElementById('gate-copy-btn');
    const gateStatus = document.getElementById('gate-status');
    const gateRubric = document.getElementById('gate-rubric');
    if (feynmanEl && checkBtn) {
      const updateGate = () => {
        const ready = feynmanEl.value.trim().length >= 40;
        checkBtn.disabled = !ready;
        checkBtn.textContent = ready ? 'Show Self-Check Rubric' : 'Unlock Self-Check Rubric (type ≥ 40 chars first)';
      };
      feynmanEl.addEventListener('input', updateGate);
      checkBtn.addEventListener('click', () => { if (!checkBtn.disabled && gateRubric) gateRubric.classList.add('show'); });
    }
    if (copyBtn && feynmanEl && transferEl) {
      copyBtn.addEventListener('click', () => {
        const title = document.querySelector('h1')?.textContent.trim() || document.title;
        const payload =
          `You are a Socratic Tutor for "${title}".\n` +
          `Rules: Evaluate my answers below against the correct principles. Do NOT reveal the full model answer immediately. Praise what is accurate, identify gaps or misconceptions, and ask 1–2 targeted probing questions to guide me.\n\n` +
          `1) Feynman Explanation:\n${feynmanEl.value.trim()}\n\n` +
          `2) Transfer Drill:\n${transferEl.value.trim()}`;
        navigator.clipboard?.writeText(payload).then(() => {
          if (gateStatus) gateStatus.textContent = 'Copied prompt + answers! Paste (Ctrl+V) into Gemini, ChatGPT, or Antigravity chat for Socratic feedback.';
        });
      });
    }

    // NOTE: Do NOT embed the Podcast Player in lesson pages. Reuse the chunked GC-safe Web Speech engine below ONLY inside review/ pages or the E-Book's Audio Review tab.
    const podBox = document.querySelector('.podcast-box');
    if (podBox && 'speechSynthesis' in window) {
      const lines = Array.from(podBox.querySelectorAll('.podcast-line'));
      const playBtn = document.getElementById('pod-play');
      const stopBtn = document.getElementById('pod-stop');
      const rateSel = document.getElementById('pod-rate');
      const voiceSel = document.getElementById('pod-voice');
      const statusEl = document.getElementById('pod-status');
      const lang = podBox.dataset.podcastLang || 'en-US';
      const langPrefix = lang.split('-')[0].toLowerCase();
      let matchingVoices = [];
      let queue = [];
      let qIdx = 0;
      let isPlaying = false;
      let activeUtter = null; // Prevent Chromium GC from cutting off speech mid-sentence

      const splitIntoChunks = (rawText, maxLen = 85) => {
        const clean = rawText.replace(/\s+/g, ' ').trim();
        if (!clean) return [];
        const parts = clean.split(/(?<=[.!?।])\s+|\s{1,}/).filter(Boolean);
        const chunks = [];
        let buf = '';
        for (const p of parts) {
          if (buf && (buf.length + 1 + p.length) > maxLen) {
            chunks.push(buf.trim());
            buf = p;
          } else {
            buf = buf ? `${buf} ${p}` : p;
          }
        }
        if (buf.trim()) chunks.push(buf.trim());
        return chunks.length ? chunks : [clean];
      };

      const loadVoices = () => {
        const all = window.speechSynthesis.getVoices();
        matchingVoices = all.filter((v) => v.lang && v.lang.toLowerCase().startsWith(langPrefix));
        if (voiceSel) {
          const prev = voiceSel.value;
          voiceSel.innerHTML = '';
          if (matchingVoices.length > 0) {
            matchingVoices.forEach((v, i) => {
              const opt = document.createElement('option');
              opt.value = String(i);
              opt.textContent = `${v.name} (${v.lang})`;
              voiceSel.appendChild(opt);
            });
            if (prev && Number(prev) < matchingVoices.length) voiceSel.value = prev;
            if (statusEl) statusEl.textContent = '';
          } else {
            const opt = document.createElement('option');
            opt.value = '';
            opt.textContent = `No ${lang} voice found`;
            voiceSel.appendChild(opt);
            if (statusEl) {
              statusEl.textContent = `Tip: No ${lang} voice is installed in this browser. Open in Microsoft Edge/Chrome for built-in natural voices, or install the ${lang} voice pack in OS Speech settings.`;
            }
          }
        }
      };
      loadVoices();
      window.speechSynthesis.onvoiceschanged = loadVoices;

      const clearHighlight = () => lines.forEach((el) => el.classList.remove('speaking'));
      const speakNext = () => {
        if (!isPlaying || qIdx >= queue.length) {
          isPlaying = false;
          activeUtter = null;
          clearHighlight();
          return;
        }
        const item = queue[qIdx];
        clearHighlight();
        item.el.classList.add('speaking');
        const utter = new SpeechSynthesisUtterance(item.text);
        activeUtter = utter;
        utter.lang = lang;
        const baseIdx = parseInt(voiceSel?.value || '0', 10) || 0;
        const hostBIdx = matchingVoices.length > 1 ? (baseIdx + 1) % matchingVoices.length : baseIdx;
        utter.voice = item.speaker === 'Host B' ? matchingVoices[hostBIdx] : matchingVoices[baseIdx];
        utter.rate = parseFloat(rateSel?.value || '1');
        utter.pitch = item.speaker === 'Host B' ? 1.06 : 0.95;
        const advance = () => {
          if (!isPlaying) return;
          qIdx += 1;
          setTimeout(speakNext, 60);
        };
        utter.onend = advance;
        utter.onerror = advance;
        window.speechSynthesis.speak(utter);
      };

      playBtn?.addEventListener('click', () => {
        window.speechSynthesis.cancel();
        loadVoices();
        if (matchingVoices.length === 0) {
          if (statusEl) {
            statusEl.textContent = `Cannot play: no ${lang} voice found in this browser (using an English voice would skip non-English text). Open in Microsoft Edge or install the ${lang} voice pack in OS Settings.`;
          }
          return;
        }
        queue = [];
        lines.forEach((el) => {
          const raw = el.dataset.speak || el.textContent.replace(/^[^:]+:\s*/, '');
          splitIntoChunks(raw).forEach((chunk) => {
            queue.push({ el, speaker: el.dataset.speaker || 'Host A', text: chunk });
          });
        });
        qIdx = 0;
        isPlaying = true;
        setTimeout(speakNext, 80);
      });
      stopBtn?.addEventListener('click', () => {
        isPlaying = false;
        activeUtter = null;
        window.speechSynthesis.cancel();
        clearHighlight();
      });
    }
  </script>
</body>
</html>
```

---

## 2. Reference Cheat-Sheet Template (`reference/<topic>.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Reference — Topic</title>
  <style>
    :root {
      --bg: #ffffff;
      --surface: #f6f8fa;
      --border: #d0d7de;
      --text: #1f2328;
      --muted: #59636e;
      --accent: #0969da;
      --code-bg: #f0f3f6;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0d1117;
        --surface: #161b22;
        --border: #30363d;
        --text: #e6edf3;
        --muted: #8b949e;
        --accent: #58a6ff;
        --code-bg: #1c2128;
      }
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 2rem 1.25rem 4rem;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      line-height: 1.55;
    }
    main { max-width: 900px; margin: 0 auto; }
    table { width: 100%; border-collapse: collapse; margin: 1rem 0 2rem; }
    th, td {
      border: 1px solid var(--border);
      padding: 0.65rem 0.8rem;
      text-align: left;
      vertical-align: top;
    }
    th { background: var(--surface); }
    code {
      background: var(--code-bg);
      padding: 0.12rem 0.35rem;
      border-radius: 5px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 0.88em;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
    }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1rem;
    }
    .muted { color: var(--muted); font-size: 0.9rem; }
  </style>
</head>
<body>
  <main>
    <div class="course-eyebrow" style="font-size:0.85rem;font-weight:600;color:var(--accent);margin-bottom:0.35rem;">Course: <!-- Course Title from MISSION.md --></div>
    <h1>Co-Created Reference Skeleton: Topic</h1>
    <p class="muted"><strong>Generation Effect:</strong> Fill in each blank cell in your own words after passing the lesson gate, then paste into chat for tutor verification &amp; formatting.</p>

    <h2>Core Concepts &amp; Rules (Learner-Authored)</h2>
    <table>
      <thead>
        <tr><th>Concept / Pattern</th><th>When to use (your own words)</th><th>Example / Pitfall</th><th>Status</th></tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Pattern A</strong></td>
          <td><textarea rows="2" style="width:100%;font:inherit;" placeholder="Write in your own words..."></textarea></td>
          <td><textarea rows="2" style="width:100%;font:inherit;" placeholder="Your example or common mistake..."></textarea></td>
          <td><span class="muted">pending</span></td>
        </tr>
      </tbody>
    </table>

    <h2>Glossary (Learner-Authored)</h2>
    <div class="grid">
      <div class="card">
        <strong>Term</strong>
        <textarea rows="2" style="width:100%;margin-top:0.4rem;font:inherit;" placeholder="One-sentence operational definition in your own words..."></textarea>
      </div>
    </div>
  </main>
</body>
</html>
```


---

## 3. Editorial Magazine E-Book & Audiobook Template (`ebook/<topic>-ebook.html`)

Use this **Canva Editorial Magazine + Audiobook Reader** design pattern whenever generating a course summary E-Book (`ebook/<topic>-ebook.html`):

- **Palette (Espresso / Warm Taupe / Cream):**
  - Light mode: `--bg: #ede7e1`, `--surface: #ffffff`, `--text: #3a2e27`, `--muted: #78695f`, `--accent: #5a463a`, `--taupe: #d6ccc2`, pull-quote border `#a67b60`.
  - Dark mode (`html[data-theme="dark"]`): `--bg: #171412`, `--surface: #221d1a`, `--text: #f3ede7`, `--accent: #c9a68a`.
- **Signature Editorial Elements:**
  - Deep espresso cover card with arch-top thumbnail (`border-radius: 90px 90px 14px 14px`) and course title eyebrow.
  - Magazine chapter cards with vertical right-side taupe spine (`border-right: 12px solid #d6ccc2`), circular chapter badges (`border-radius: 50%`), arch-top photo frames (`border-radius: 120px 120px 14px 14px`), and italicized pull-quote takeaway blocks.
  - **Top App Bar:** live `Aa` font-size range slider (15–22px), 1-click Light/Dark mode toggle, link to Quick Reference, and 1-click **Print / Save as PDF** (`window.print()`).
  - **3 Interactive Tabs:**
    1. **Read E-Book** (all chapter cards + verified offline images with 2-part teaching captions + summary table)
    2. **Chapters Directory** (circular chapter cards linking both to the E-Book chapter anchor and the interactive `lessons/NN-*.html`)
    3. **Audio Podcast Player** (arch-top cover art, animated CSS waveform bars, circular espresso Play button, voice & speed selectors, live-highlighted transcript using the chunked GC-safe `speechSynthesis` engine from Section 1, hidden cleanly in `@media print`).


---

## 4. Interactive 16:9 Web Presentation Deck Template (`slides/NN-<slug>-slides.html`)

Use this zero-dependency Reveal.js-style 16:9 presentation deck whenever creating teaching slides.

**Design & QA Rules:**
- **Max 3–4 short lines of text per slide** — prioritize custom inline SVG diagrams, data tables, and **verified primary-source photographs** (downloaded offline to `assets/`, visually checked with `read_file`, with non-obstructing numbered callout pins when explaining hardware/anatomy/UI).
- **Visual Integrity (No AI Hallucination):** **NEVER use AI-generated images for factual, scientific, technical, or historical content.** If AI art is used strictly as metaphorical/decorative cover art, display a visible label underneath: `"ภาพจำลองจาก AI — ไม่ใช่ภาพข้อเท็จจริง" / "AI-generated illustration — not a factual depiction"`.
- **Active Retrieval Slide:** Include at least one discussion/retrieval prompt slide per deck (question shown without the answer) so the deck supports active recall, not passive listening.
- **Projector Full-Viewport Auto-Scaling:** Use a fixed `1200px × 675px` 16:9 stage scaled proportionally via `transform: scale(Math.min((innerWidth - pad)/1200, (innerHeight - pad)/675))` on `resize` and `fullscreenchange` so slides fill Full HD / 4K projectors edge-to-edge with zero wasted outer border.
- **Themes (Domain-Matched Editorial — Never Generic Corporate Diamonds):**
  - **Editorial Darkroom & Archival Paper (Default):** Matte obsidian outer canvas `#0C0D0F`, warm archival slide surface `#FAF8F4` (or `#14161A` darkroom break slides), focus-scale vermilion `#D44D15` / `#E85D22`, hairline 1px viewfinder corner brackets `┌ ┘`, monospace technical labels, and **uncropped rectangular photo frames** (avoid rotated 45° diamond photo crops that cut off image corners).
  - **Clean Swiss Editorial:** `#FFFFFF` / `#F6F4EF` canvas, Ink `#141517`, subject-matched accent, crisp grid hairlines.
- **Typography:** `"IBM Plex Sans Thai", "Prompt", "Noto Sans Thai", "Leelawadee UI", system-ui, sans-serif`.
- **Keyboard & Presenter UX:** `←` / `→` / `Space` navigate slides, `N` toggles Speaker Notes, `O` toggles Overview grid, `F` toggles Fullscreen, centered bottom control pill (never overlapping slide page numbers), and `@media print` exports clean 16:9 landscape PDF pages.
- **Visual QA Gate:** Capture rendered slide PNGs with headless Chrome/Edge (`--headless=new --screenshot`) and inspect via `read_file` to ensure zero overflow, clipping, or callout-pin misalignment before delivery.

```html
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Slides — Course Title</title>
  <style>
    :root {
      --bg: #f4f7fa;
      --slide-bg: #ffffff;
      --navy: #0f2a4a;
      --mint: #10b981;
      --mint-soft: #ecfdf5;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; }
    html, body {
      margin: 0; height: 100%;
      background: var(--bg);
      color: var(--text);
      font-family: "IBM Plex Sans Thai", "Prompt", "Noto Sans Thai", "Leelawadee UI", system-ui, sans-serif;
      overflow: hidden;
    }
    .deck {
      width: 100vw; height: 100vh;
      display: flex; align-items: center; justify-content: center;
      padding: 24px;
    }
    .slide {
      display: none;
      width: min(96vw, 1280px);
      aspect-ratio: 16 / 9;
      background: var(--slide-bg);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 48px 56px;
      box-shadow: 0 20px 50px rgba(15, 42, 74, 0.08);
      flex-direction: column;
      justify-content: space-between;
      position: relative;
      overflow: hidden;
    }
    .slide.active { display: flex; }
    .slide-eyebrow { font-size: 0.9rem; font-weight: 700; color: var(--mint); letter-spacing: 0.04em; text-transform: uppercase; }
    .slide h1 { margin: 8px 0 12px; font-size: clamp(1.9rem, 3.2vw, 2.8rem); color: var(--navy); line-height: 1.25; }
    .slide h2 { margin: 6px 0 16px; font-size: clamp(1.5rem, 2.4vw, 2.1rem); color: var(--navy); line-height: 1.3; }
    .slide-body { flex: 1; display: grid; grid-template-columns: 1fr 1fr; gap: 32px; align-items: center; }
    .slide-points { list-style: none; padding: 0; margin: 0; display: grid; gap: 14px; font-size: clamp(1rem, 1.35vw, 1.25rem); line-height: 1.6; }
    .slide-points li { padding-left: 18px; border-left: 4px solid var(--mint); }
    .diagram-box { background: var(--bg); border: 1px solid var(--border); border-radius: 16px; padding: 20px; text-align: center; }
    .slide-footer { display: flex; justify-content: space-between; font-size: 0.85rem; color: var(--muted); border-top: 1px solid var(--border); padding-top: 12px; }
    .controls {
      position: fixed; bottom: 16px; right: 24px; z-index: 20;
      display: flex; gap: 8px; background: rgba(255,255,255,0.92);
      border: 1px solid var(--border); border-radius: 999px; padding: 6px 12px;
      box-shadow: 0 4px 16px rgba(15,42,74,0.1);
    }
    .controls button {
      border: none; background: transparent; color: var(--navy);
      font-weight: 600; cursor: pointer; padding: 4px 10px; border-radius: 999px; font-family: inherit;
    }
    .controls button:hover { background: var(--mint-soft); color: var(--mint); }
    .progress { position: fixed; top: 0; left: 0; height: 4px; background: var(--mint); transition: width 0.25s ease; z-index: 30; }
    .notes {
      display: none; position: fixed; left: 24px; bottom: 16px; max-width: 520px; z-index: 25;
      background: var(--navy); color: #f8fafc; padding: 14px 18px; border-radius: 14px; font-size: 0.9rem; line-height: 1.55;
    }
    .notes.show { display: block; }
    @media print {
      @page { size: landscape; margin: 0; }
      html, body { overflow: visible; height: auto; background: #fff; }
      .deck { display: block; padding: 0; height: auto; }
      .slide { display: flex !important; width: 100vw; height: 100vh; border-radius: 0; box-shadow: none; page-break-after: always; }
      .controls, .progress, .notes { display: none !important; }
    }
  </style>
</head>
<body>
  <div class="progress" id="progress"></div>
  <div class="deck" id="deck">
    <section class="slide active" data-note="Speaker note for Slide 1.">
      <div>
        <div class="slide-eyebrow">Course Title • Module 01</div>
        <h1>Presentation Title</h1>
      </div>
      <div class="slide-body">
        <ul class="slide-points">
          <li>Point 1 (concise, max 3–4 lines per slide)</li>
          <li>Point 2 (pair with SVG diagram or verified visual)</li>
        </ul>
        <div class="diagram-box">
          <!-- Custom inline SVG diagram or verified ../assets/ image -->
          <svg viewBox="0 0 360 180" width="100%"><rect x="20" y="30" width="320" height="120" rx="14" fill="#ecfdf5" stroke="#10b981" stroke-width="2"/></svg>
        </div>
      </div>
      <div class="slide-footer"><span>Course Name</span><span>1 / 1</span></div>
    </section>
  </div>
  <div class="notes" id="notes"></div>
  <div class="controls">
    <button type="button" id="prev">Prev</button>
    <button type="button" id="next">Next</button>
    <button type="button" id="toggle-notes">Notes (N)</button>
    <button type="button" id="print-pdf">PDF</button>
  </div>
  <script>
    const slides = Array.from(document.querySelectorAll('.slide'));
    const progress = document.getElementById('progress');
    const notesEl = document.getElementById('notes');
    let idx = 0;
    const render = () => {
      slides.forEach((s, i) => s.classList.toggle('active', i === idx));
      progress.style.width = `${((idx + 1) / slides.length) * 100}%`;
      notesEl.textContent = slides[idx].dataset.note || 'No speaker notes for this slide.';
    };
    const go = (d) => { idx = Math.max(0, Math.min(slides.length - 1, idx + d)); render(); };
    document.getElementById('prev').onclick = () => go(-1);
    document.getElementById('next').onclick = () => go(1);
    document.getElementById('toggle-notes').onclick = () => notesEl.classList.toggle('show');
    document.getElementById('print-pdf').onclick = () => window.print();
    window.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowRight' || e.key === ' ') go(1);
      if (e.key === 'ArrowLeft') go(-1);
      if (e.key.toLowerCase() === 'n') notesEl.classList.toggle('show');
      if (e.key.toLowerCase() === 'f') document.documentElement.requestFullscreen?.();
    });
    render();
  </script>
</body>
</html>
```


---

## 5. Click-to-Zoom Uncropped Image Lightbox (Include on All Pages with Images)

Add this zero-dependency Lightbox snippet to every lesson, E-Book, and slide deck containing images so clicking any cropped or diamond-framed image opens the full, uncropped original (`object-fit: contain`) with its caption and `Esc`/click-outside to close:

```html
<!-- CSS: img { cursor: zoom-in; } .img-lightbox { display:none; position:fixed; inset:0; z-index:9999; background:rgba(10,14,22,0.88); backdrop-filter:blur(8px); align-items:center; justify-content:center; flex-direction:column; padding:24px; } .img-lightbox.open { display:flex; } .img-lightbox img { max-width:92vw; max-height:82vh; object-fit:contain; border-radius:12px; cursor:zoom-out; } -->
<div class="img-lightbox" id="img-lightbox" role="dialog" aria-modal="true">
  <button type="button" id="lb-close">✕ Close (Esc)</button>
  <img id="lb-img" src="" alt="" />
  <div id="lb-cap"></div>
</div>
```


---

## 6. Psychometric Self-Assessment & Completion Badge (`certificates/unit-cert.html` + `assets/exam-bank.js`)

Use this pattern when an educator or course needs an offline self-assessment check alongside optional official LMS exams:

- **Psychometric Item Bank (`assets/exam-bank.js`):**
  - Maintain **≥ 12–15 items per unit**; draw **10 randomized items** per attempt with **4 equal-length plausible options** (no joke distractors, no length clues) and shuffle both question and option order every attempt.
  - Embed verified real photos (`../assets/*.jpg`) or inline SVG visuals (histograms, HUDs, diagrams) for visual-literacy subjects.
- **Delayed Feedback on Fail:** If score `< 80%`, show **only** score + list of missed topics to review + a "Reshuffle New Set" button. **Never highlight the correct answers on a failed attempt.**
- **Mastery Gate Connection:** Track completed lesson Feynman Gates in `localStorage` and display prerequisite status chips linking back to incomplete lessons.
- **Assessment Integrity (`assets/instructor-config.js`):**
  - **NEVER store real handwritten instructor signatures (Base64 PNG) in client-side JS** — offline HTML is inspectable via DevTools.
  - Label the A4 Landscape printable PDF honestly as a **Self-Assessment Completion Badge** (`SELF-ASSESSMENT RECORD — not an official LMS grade`).
  - Provide `officialExamUrls: { 1: "https://forms.office.com/..." }` so educators link real Microsoft Forms / LMS exams for graded university credit.
