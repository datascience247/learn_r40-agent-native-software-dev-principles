<!-- markdownlint-disable MD041 MD033 MD045 -->

<div align="center">
  <br>
  <h1>🧠 Agent-Native Software Design Doctrine</h1>
  <p>
    <strong>A 14-lesson course on engineering philosophy for AI coding agents</strong>
  </p>
  <p>
    <em>What standing software-design philosophy should an AI coding agent embody?</em>
  </p>
  <br>
</div>

---

## 📖 About

This is a complete, self-contained curriculum I built to learn how to design and configure an AI coding agent with **senior-level engineering judgment**. The course distills the validated canon of software engineering — from Brooks to Ousterhout, Parnas to Metz — and translates it for a world where both the author and maintainer are LLM agents with fresh, limited context.

The core question it answers:

> **What standing software-design philosophy should an AI coding agent embody — distilled from the validated canon, with genuine disagreements surfaced as explicit choices, and translated for the case where the author and maintainer are both LLM agents with fresh, limited context?**

### Why this exists

A generic coding agent writes code that *runs* but lacks taste. This course is about giving it taste — by encoding the field's best thinking into crisp, constraint-anchored rules that work within an agent's attention budget.

---

## 🗺️ Course Structure

| Module | Lessons | Focus |
|--------|---------|-------|
| **I: Foundations** | 1–2 | Why software design matters; defining "good" design |
| **II: Core Principles** | 3–5 | Complexity, information hiding, coupling, cohesion, locality, error handling |
| **III: The Great Debates** | 6–8 | Small functions vs deep modules, DRY vs abstraction, comments, TDD, inheritance, DDD |
| **IV: Agent-Native Translation** | 9–10 | How agents read differently; 5 new agent-specific principles |
| **V: The Doctrine** | 11–12 | The minimal base doctrine; the layer override matrix |
| **VI: Application** | 13–14 | Writing constraint-anchored rules; configuring your agent harness |

**Each lesson:** ~15–30 minutes, dark mode HTML, includes an exercise with retrieval practice.

---

## 🚀 Quick Start

Open the course from any browser:

```bash
# Clone the repo
git clone https://github.com/your-username/agent-native-design-doctrine.git
cd agent-native-design-doctrine

# Open the course index
open index.html
```

Navigate through the 14 lessons sequentially, or jump to any topic from the course home page.

---

## 📚 What You'll Learn

<details>
<summary><strong>Module I: Foundations</strong> — Why any of this matters</summary>

- **Lesson 1:** The hidden tax of complexity (Brooks), why generic agents produce tasteless code, the four-layer model for agent rules
- **Lesson 2:** The four dimensions of design quality, the trade-off mindset, the evidence-tagging system (empirical / consensus / contested / folklore)
</details>

<details>
<summary><strong>Module II: Core Principles</strong> — The knowledge</summary>

- **Lesson 3:** Essential vs accidental complexity, Parnas' information hiding, Ousterhout's deep modules
- **Lesson 4:** Separation of concerns, the coupling spectrum, cohesion types, CBO & LCOM metrics
- **Lesson 5:** Locality of co-change, naming conventions (folklore alert), failing loudly vs silently
</details>

<details>
<summary><strong>Module III: The Great Debates</strong> — Where authorities disagree</summary>

- **Lesson 6:** Small functions (Clean Code) vs deep modules (APoSD) — with Hatton's empirical defect-density curve
- **Lesson 7:** DRY vs "The Wrong Abstraction" — the Rule of Three and Metz's argument
- **Lesson 8:** Comments (failure vs essential record), TDD (what the meta-analysis shows), inheritance vs composition, DDD vs simplicity
</details>

<details>
<summary><strong>Module IV: Agent-Native Translation</strong> — How it changes for agents</summary>

- **Lesson 9:** The attention budget, lost-in-the-middle, the tool-call tax, 5 human principles that mislead agents
- **Lesson 10:** Zero-state comprehensibility, context isolation, closed-loop quality gating, state externalization, structured context rotation
</details>

<details>
<summary><strong>Module V: The Doctrine</strong> — The rules themselves</summary>

- **Lesson 11:** 6 non-negotiable invariants, 3 overridable preferences, 1 handover protocol — the proposed Layer 1 ruleset
- **Lesson 12:** The layer override matrix — how Layer 1 interacts with domain packs, project conventions, and operational modes
</details>

<details>
<summary><strong>Module VI: Application</strong> — Your agent</summary>

- **Lesson 13:** Writing constraint-anchored rules — the "must/must not" format, the four tests for rule quality
- **Lesson 14:** Designing your own layered agent configuration — the capstone exercise
</details>

---

## 🏷️ Evidence Tags

Every principle in the course is tagged with its evidence bar:

| Tag | Meaning |
|-----|---------|
| <kbd>Empirical</kbd> | Backed by studies with measured effect sizes |
| <kbd>Broad Consensus</kbd> | Widely agreed across authorities, not rigorously proven |
| <kbd>Contested</kbd> | Authorities actively disagree; both sides presented |
| <kbd>Folklore</kbd> | Commonly repeated, little evidence found |

---

## 📁 Repository Structure

```
.
├── index.html                 # Course home page (start here)
├── README.md                  # This file
├── MISSION.md                 # Learning mission
├── RESOURCES.md               # Curated books, papers, communities
├── NOTES.md                   # Learner's exercise answers
├── lessons/
│   ├── 0001-why-software-...html
│   ├── 0002-what-is-good-...html
│   ├── ...                    
│   └── 0014-configuring-...html
├── reference/                 # Reference documents (glossaries, cheat sheets)
└── learning-records/          # Learning history
```

---

## 🌐 External Sources

The lessons cite real, verifiable sources including:

- **Wikipedia** — No Silver Bullet, Information Hiding, Coupling, Cohesion, ISO/IEC 9126, Clean Code
- **Papers** — Parnas (1972), Chidamber & Kemerer (1994), Hatton (1997), Rafique & Mišić (2013)
- **Books** — Ousterhout, Martin, Hunt & Thomas, McConnell, Feathers, Brooks, Fowler, Evans
- **Essays** — Metz ("The Wrong Abstraction"), The Grug Brained Developer
- **Discussions** — Ousterhout vs Martin (GitHub)

All external links are embedded in the lesson HTML files.

---

## 🛠️ Built With

- Plain HTML, CSS, and a bit of JavaScript-free dark-mode styling
- IBM Plex font family via Google Fonts
- No frameworks, no build tools — open `index.html` and go

---

## 📄 License

This project is for learning and portfolio purposes. External sources and referenced works retain their own licenses.

---

<div align="center">
  <br>
  <p>
    <em>Design philosophy is wisdom and judgement when it comes to design.<br>
    Wisdom is understanding the long term consequences of decisions.<br>
    Judgement is understanding the tradeoffs between decisions.</em>
  </p>
  <br>
</div>
