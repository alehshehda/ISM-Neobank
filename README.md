# Security Incident Management and Response in a Neobank Environment

[![View PDF](https://img.shields.io/badge/View-PDF-blue?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://alehshehda.github.io/ISM-Neobank/ISM-Neobank.pdf)
[![Download PDF](https://img.shields.io/badge/Download-PDF-success?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alehshehda/ISM-Neobank/releases/download/latest/ISM-Neobank.pdf)

Project documentation for the **Information Security Management** course (*Zarządzanie bezpieczeństwem informacji*) at Wrocław University of Science and Technology, Faculty of Information and Communication Technology (Cybersecurity).

## Overview

- **Regulatory & Normative Alignment:** Mapping incident management requirements for a digital banking environment against applicable standards and regulations.
- **Incident Response Plan (IRP):** Organizational structure, escalation paths, roles, and operational incident classification.
- **Playbooks, Case Study & KPIs:** Actionable response playbooks, evidence-handling forms, incident metrics, and a simulated response walkthrough.

## Repository Structure

```text
main.tex                              main LaTeX document file
.github/
  workflows/
    compile.yml                       automated PDF build, Pages, and release workflow
config/
  metadata.tex                        document metadata and optional section toggles
  theme-pwr.tex                       WUST visual theme and colors
preamble/                             packages, page styles, macros, and table settings
frontmatter/
  titlepage.tex                       title page layout
  abbreviations.tex                   list of abbreviations and acronyms
chapters/
  1_wstep.tex                         Introduction and organization profile
  2_wymogi_regulacyjne.tex            Regulatory requirements and normative foundations
  3_organizacja_procesu.tex           Incident management process and response plan (IRP)
  4_playbooki_operacyjne.tex          Operational playbooks, incident register, and evidence handling
  5_studium_przypadku.tex             Case study, post-incident activities, and KPIs
  6_podsumowanie.tex                  Summary and conclusions
appendices/
  A_szablony_formularzy.tex           Incident forms and report templates
bib/
  references.bib                      BibTeX bibliography database
  plabbrv-fixed.bst                   Polish bibliography style
images/                               figures and diagrams
logos/                                university logos
```

## Authors

- Aleh Shehda
- Aliaksei Lapachuk
- Maksym Buhai

**Supervisor:** dr inż. Tomasz Krzysztof Janiczek

## Build

The PDF is compiled automatically to `ISM-Neobank.pdf` via [`.github/workflows/compile.yml`](.github/workflows/compile.yml) (using [`alehshehda/latex-workflows`](https://github.com/alehshehda/latex-workflows)) when LaTeX sources change, updating the `latest` release and GitHub Pages.
