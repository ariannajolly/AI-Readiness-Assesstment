<a id="readme-top"></a>

<div align="center">

<img src="assets/hero-intro.png" alt="Organizational AI Readiness Assessment, a tool by Arianna Jolly, with the headline Is Your Organization Ready for AI" width="840">

<h1>Organizational AI Readiness Assessment</h1>

<p><strong>Diagnose your organization's readiness for AI across five human-centered dimensions.</strong></p>

<p>
  <a href="https://ariannajolly.github.io/AI-Readiness-Assessment/"><strong>View Live Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ariannajolly/AI-Readiness-Assessment/issues">Report a Bug</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ariannajolly/AI-Readiness-Assessment/issues">Request a Feature</a>
</p>

<p>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-C4860A?style=for-the-badge"></a>
  <a href="https://ariannajolly.github.io/AI-Readiness-Assessment/"><img alt="Live Demo" src="https://img.shields.io/badge/Live-Demo-027A6F?style=for-the-badge"></a>
  <img alt="No build step" src="https://img.shields.io/badge/No_Build_Step-Single_File-1E2D45?style=for-the-badge">
</p>

<p>
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-1E2D45?style=flat-square&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1E2D45?style=flat-square&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-1E2D45?style=flat-square&logo=javascript&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-027A6F?style=flat-square&logo=supabase&logoColor=white">
  <img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-027A6F?style=flat-square">
</p>

</div>

---

<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li><a href="#about-the-project">About the Project</a></li>
    <li><a href="#the-five-dimensions">The Five Dimensions</a></li>
    <li><a href="#features">Features</a></li>
    <li><a href="#built-with">Built With</a></li>
    <li><a href="#how-it-works">How It Works</a></li>
    <li><a href="#screenshots">Screenshots</a></li>
    <li><a href="#getting-started">Getting Started</a></li>
    <li><a href="#the-data-pipeline">The Data Pipeline</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#author">Author</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

## About the Project

Most AI implementations fail not because of the technology, but because the organizational foundations were not ready to receive it.

The Organizational AI Readiness Assessment is a lightweight, single-page tool that helps organizations understand how prepared they are to adopt AI responsibly. Through 15 questions across five human-centered dimensions, it produces an overall readiness score, a visual profile, and prioritized recommendations grounded in established frameworks like the NIST AI Risk Management Framework and the EU AI Act. It runs entirely in the browser, needs no accounts, and is built to be privacy-conscious.

<div align="center">
  <a href="https://ariannajolly.github.io/AI-Readiness-Assessment/">
    <img src="assets/screenshot-results.png" alt="Results report showing an overall readiness score of 92 out of 100, a radar chart across the five dimensions, dimension bars, and prioritized recommendations" width="720">
  </a>
</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## The Five Dimensions

AI strategy is fundamentally an organizational design problem, not a technology problem. The assessment measures readiness across five human-centered dimensions:

| # | Dimension | The question it answers |
|---|-----------|-------------------------|
| 1 | **Data Infrastructure** | Does your organization collect the right data, structured to actually inform decisions? |
| 2 | **Decision Culture** | Do evidence and psychological safety let honest analysis reach decision-makers? |
| 3 | **Leadership Alignment** | Is leadership clear on the problems AI should solve, and do they treat adoption as human change? |
| 4 | **Workforce Preparedness** | Does the workforce have the AI literacy and transition support to adopt tools, not resist them? |
| 5 | **Governance and Ethics** | Are there formal policies for AI selection, testing, bias review, and human oversight? |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Features

| Feature | Description |
|---------|-------------|
| **Five-dimension diagnosis** | Scores readiness across Data Infrastructure, Decision Culture, Leadership Alignment, Workforce Preparedness, and Governance and Ethics |
| **15 focused questions** | Three per dimension, each scored on a 1 to 4 scale |
| **Overall readiness score** | A single score out of 100 with a named readiness level |
| **Interactive radar chart** | Rendered with the native HTML Canvas API, no charting library |
| **Dimension bars** | Each area shown as a color-coded percentage |
| **Prioritized recommendations** | Guidance generated from your weakest-scoring dimensions, labeled High, Medium, or Low |
| **Framework grounded** | References the NIST AI RMF and the EU AI Act throughout |
| **Optional data pipeline** | Anonymized results can be saved to a Supabase backend for analysis, off by default |
| **Zero dependencies** | No frameworks, no build step, and it fails silently if a database is not configured |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Built With

- **HTML5**
- **CSS3**
- **Vanilla JavaScript**, no frameworks and no build step
- **HTML Canvas API** for the radar chart
- **Supabase and PostgreSQL**, optional backend accessed via the REST API with Row Level Security
- **GitHub Pages** for static hosting

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## How It Works

Each answer is scored 1 to 4. Each dimension has three questions, so a dimension scores out of 12, then converts to a percentage. The overall readiness score is the average of the five dimension percentages.

```mermaid
flowchart LR
  A[Intro] --> B[15 Questions<br>3 per dimension]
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

The resulting score maps to a readiness level:

| Score range | Readiness level |
|-------------|-----------------|
| 80 to 100 | **AI-Ready Organization** |
| 60 to 79 | **Emerging AI Readiness** |
| 40 to 59 | **Developing Foundations** |
| 0 to 39 | **Early Stage, Build First** |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Screenshots

<div align="center">

<img src="assets/screenshot-question.png" alt="A question screen in the Data Infrastructure dimension with four scored answer options and a progress bar" width="720">

<br><br>

<img src="assets/radar.png" alt="Radar chart showing readiness across the five dimensions" width="460">

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

No installation, no build step, and no dependencies.

**Use the hosted version**

Open the [live demo](https://ariannajolly.github.io/AI-Readiness-Assessment/) and begin the assessment.

**Run it locally**

```bash
git clone https://github.com/ariannajolly/AI-Readiness-Assessment.git
cd AI-Readiness-Assessment
open index.html
```

The tool runs entirely in your browser. Saving to a database is optional and stays off until you configure it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## The Data Pipeline

Every completed assessment can be saved as an anonymized record, turning a single-page tool into a small end-to-end analytics engineering pipeline: collection in the browser, storage in PostgreSQL, analysis in SQL, and visualization in Power BI or Tableau.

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

Data collection is anonymous and voluntary. No names, no identifying details, only optional industry, organization size, and role context plus the scores. Row Level Security allows anonymous inserts but restricts reads to the authenticated owner, so the raw data stays private. The full schema, policies, analysis queries, and Power BI connection steps live in **[DATABASE_SETUP.md](DATABASE_SETUP.md)**.

The tool never blocks on the database. If keys are not configured, it fails silently and the experience is unchanged.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

- [x] Five-dimension scoring engine with radar visualization
- [x] Prioritized recommendations from weakest dimensions
- [x] Optional anonymized Supabase data pipeline with Row Level Security
- [ ] Public Power BI and Tableau dashboards built from collected data
- [ ] Accessibility pass for full keyboard and screen-reader support

See the [open issues](https://github.com/ariannajolly/AI-Readiness-Assessment/issues) for a full list of proposed features and known items.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions, issues, and feature requests are welcome. If you have a suggestion that would improve the tool:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/your-idea`)
3. Commit your changes (`git commit -m 'Add your idea'`)
4. Push to the branch (`git push origin feature/your-idea`)
5. Open a pull request

You can also simply open an [issue](https://github.com/ariannajolly/AI-Readiness-Assessment/issues) with the tag "enhancement."

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Author

<div align="center">

**Arianna Jolly**

PhD Candidate, Engineering and Computing Education, Florida International University
AI Researcher and Systems Strategist · Organizational Design · Human-Centered AI

<a href="https://linkedin.com/in/ariannajolly">LinkedIn</a> · <a href="https://github.com/ariannajolly">GitHub</a>

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [EU AI Act](https://artificial-intelligence-act.eu/)
- [Shields.io](https://shields.io/) for the badges
- [Google Fonts](https://fonts.google.com/): DM Serif Display, DM Sans, DM Mono, and Fraunces

<p align="right">(<a href="#readme-top">back to top</a>)</p>
