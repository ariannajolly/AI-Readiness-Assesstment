<h1 align="center">Organizational AI Readiness Assessment</h1>

<p align="center">
  <em>Most AI implementations fail not because of the technology,<br>
  but because the organizational foundations were not ready to receive it.</em>
</p>

<p align="center">
  <a href="https://ariannajolly.github.io/AI-Readiness-Assesstment/"><img alt="Live Tool" src="https://img.shields.io/badge/Live_Tool-Launch_Assessment-027A6F?style=for-the-badge&logo=github"></a>
  <img alt="Built with" src="https://img.shields.io/badge/Built_with-HTML_·_CSS_·_JS-1E2D45?style=for-the-badge">
  <img alt="No frameworks" src="https://img.shields.io/badge/No_frameworks-Zero_build_step-C4860A?style=for-the-badge">
</p>

<p align="center">
  <img alt="NIST AI RMF" src="https://img.shields.io/badge/NIST-AI_RMF-027A6F">
  <img alt="EU AI Act" src="https://img.shields.io/badge/EU-AI_Act-027A6F">
  <img alt="Human-Centered Design" src="https://img.shields.io/badge/Human--Centered-Design-C4860A">
  <img alt="Data Pipeline" src="https://img.shields.io/badge/Data-Pipeline_(Supabase)-1E2D45">
</p>

---

## What this tool does

This is an interactive tool that diagnoses an organization's real readiness for AI adoption across **five human-centered dimensions**, before a single dollar is spent on AI tooling. It is built on the belief that AI strategy is fundamentally an organizational design problem, not a technology problem.

You answer **15 questions** (three per dimension). The tool returns an overall readiness score out of 100, a radar chart across the five dimensions, dimension-level scores, and prioritized recommendations grounded in established governance frameworks.

> **Why it matters:** Organizations that define the human and organizational foundations first, then adopt AI, consistently outperform those that buy the technology and hope adoption follows.

---

## The five readiness dimensions

```mermaid
mindmap
  root((AI<br>Readiness))
    Data Infrastructure
      Right data, well structured
      Trustworthy when decisions are made
      Captures human context
    Decision Culture
      Evidence over hierarchy
      Psychological safety
      Honest analysis reaches leaders
    Leadership Alignment
      Specific problems defined
      Change, not just technology
      Accountability for outcomes
    Workforce Preparedness
      AI literacy across levels
      Transition support
      Augmentation, not replacement fear
    Governance and Ethics
      Formal AI policies
      Bias and fairness review
      Human in the loop
```

| # | Dimension | The question it answers |
|---|-----------|-------------------------|
| 1 | **Data Infrastructure** | Does your organization collect the right data, structured to actually inform decisions? |
| 2 | **Decision Culture** | Do evidence and psychological safety let honest analysis reach decision-makers? |
| 3 | **Leadership Alignment** | Is leadership clear on the problems AI should solve, and do they treat adoption as human change? |
| 4 | **Workforce Preparedness** | Does the workforce have the AI literacy and transition support to adopt tools, not resist them? |
| 5 | **Governance and Ethics** | Are there formal policies for AI selection, testing, bias review, and human oversight? |

---

## How the assessment experience flows

```mermaid
flowchart LR
  A[Intro<br>Why readiness matters] --> B[15 Questions<br>3 per dimension]
  B --> C[Optional context<br>industry · size · role]
  C --> D[Scoring engine]
  D --> E[Readiness score<br>out of 100]
  D --> F[Radar chart<br>5 dimensions]
  D --> G[Prioritized<br>recommendations]
  style A fill:#1E2D45,color:#fff
  style C fill:#FEF6E4,color:#1E2D45
  style E fill:#E0F5F3,color:#0F1521
  style F fill:#E0F5F3,color:#0F1521
  style G fill:#E0F5F3,color:#0F1521
```

---

## How scoring works

Each answer is scored **1 to 4**. Each dimension has three questions, so a dimension scores out of 12, then converts to a percentage. The overall readiness score is the average of the five dimension percentages.

```mermaid
flowchart TD
  Q[Each answer<br>scored 1 to 4] --> S[Sum the 3 answers<br>per dimension out of 12]
  S --> P[Convert to a<br>dimension percentage]
  P --> O[Average the five<br>dimensions out of 100]
  O --> L{Readiness level}
  L -->|80 to 100| L1[AI-Ready Organization]
  L -->|60 to 79| L2[Emerging AI Readiness]
  L -->|40 to 59| L3[Developing Foundations]
  L -->|0 to 39| L4[Early Stage, Build First]
```

| Score range | Readiness level |
|-------------|-----------------|
| 80 to 100 | **AI-Ready Organization** |
| 60 to 79 | **Emerging AI Readiness** |
| 40 to 59 | **Developing Foundations** |
| 0 to 39 | **Early Stage, Build First** |

Recommendations are generated from your **weakest dimensions first** and labeled High, Medium, or Low priority, so the guidance is specific to where each organization actually stands.

---

## From assessment to research dataset

Every completed assessment can be saved as an anonymized record, turning a single-page tool into a small end-to-end **analytics engineering pipeline**: collection in the browser, storage in PostgreSQL, analysis in SQL, and visualization in Power BI or Tableau.

```mermaid
flowchart LR
  B[Browser form<br>HTML · CSS · JS] -->|REST POST, anon key| S[(Supabase<br>PostgreSQL)]
  S -->|Row Level Security<br>authenticated reads| Q[SQL analysis<br>queries]
  Q --> V[Power BI ·<br>Tableau dashboards]
  style B fill:#E0F5F3,color:#0F1521
  style S fill:#1E2D45,color:#fff
  style Q fill:#FEF6E4,color:#1E2D45
  style V fill:#FEF6E4,color:#1E2D45
```

Data collection is **anonymous and voluntary**. No names, no identifying details, only optional industry, organization size, and role context plus the scores. Row Level Security allows anonymous inserts but restricts reads to the authenticated owner, so the raw data stays private. The full schema, policies, analysis queries, and Power BI connection steps live in **[DATABASE_SETUP.md](DATABASE_SETUP.md)**.

> The tool never blocks on the database. If keys are not configured, it fails silently and the experience is unchanged for the user.

---

## Framework alignment

| Framework | How it shows up |
|-----------|-----------------|
| **NIST AI Risk Management Framework** | Govern, Map, Measure, Manage structure the governance dimension and recommendations |
| **EU AI Act** | Risk categories inform the governance and bias questions |
| **Human-Centered AI** | Every dimension centers the people inside the system, not just the technology |
| **Kotter 8-Step Change Model** | Frames AI adoption as an organizational change process |
| **Organizational Behavior research** | Grounds the decision culture and workforce dimensions |

---

## Run it

Open `index.html` in any browser. No installation, no build step, no dependencies. The tool runs entirely in the browser, and saving to the database is optional and off until keys are configured.

```bash
# clone and open locally
git clone https://github.com/ariannajolly/AI-Readiness-Assesstment.git
cd AI-Readiness-Assesstment
open index.html
```

Or use the hosted version: **[Launch the assessment](https://ariannajolly.github.io/AI-Readiness-Assesstment/)**

---

## About the author

**Arianna Jolly** is a PhD candidate in Engineering and Computing Education at Florida International University, working in AI enablement and organizational change. She turns research insight into practical, human-centered systems that help organizations adopt AI responsibly.

[LinkedIn](https://linkedin.com/in/ariannajolly) · [GitHub](https://github.com/ariannajolly)
