# EUCAST vs. CLSI AST Discordance & Pitfall Resolution Studio
**[🚀 Launch Live Studio](https://adilk83.github.io/AST_Discordance_Studio/)**

An interactive, zero-build-step clinical microbiology decision-support web application designed to help clinicians navigate breakpoint discordance, susceptible-only criteria, resistance mechanisms, and antimicrobial susceptibility testing (AST) pitfalls across **EUCAST**, **CLSI**, **IDSA AMR Guidance**, and **ICMR AMRSN** reference frameworks.

---

## Key Features

* **Interactive Decision Flowchart & Triage Engine:** Step through structured diagnostic and interpretive pathways (`N01`–`N30`), run scenario presets (`PR01`–`PR13`), and inspect node-level clinical guidance and edge routing.
* **Breakpoint Ledger & Side-by-Side Comparison:** Compare interpretive criteria, notes, and testing caveats across **EUCAST v16.0 / v16.1**, **CLSI M100 Ed36**, **CLSI M24S (2nd ed.)**, **IDSA AMR Guidance**, and **ICMR AMRSN** context.
* **Genotype–Phenotype & Laboratory Pitfall Explorer:** Review resistance phenotypes, mechanism traps, and method-specific testing caveats across tracks and pitfalls.
* **Responsive & Print-Ready Interface:** Works on desktop and mobile viewports (`<1024px` stage stack and bottom-sheet inspector), supports dark mode and global search (`/` or `Ctrl/Cmd+K`), and includes print/PDF styling.

---

## Project Structure

```text
AST_PITFALLS/
├── index.html
├── css/
│   └── styles.css
└── js/
    ├── data-clinical.js
    ├── data-flow.js
    ├── triage-engine.js
    └── app.js
