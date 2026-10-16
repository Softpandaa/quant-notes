# Quant Notes

Lecture notes in mathematics, statistics and quantitative finance, written from the courses I took at The Chinese University of Hong Kong (BSc) and Fordham University (MS in Quantitative Finance). They are written for students: each volume follows its courses' content, definitions and level of rigour, every result is proved or cited to a named text, and errors in the original material are corrected.

The notes are organised by topic. Each volume opens with an overview and a table of the courses it draws on, and cites the two Preliminaries volumes for the foundations.

## Volumes

| Volume | Contents |
|---|---|
| [Preliminaries I: Mathematics](notes/Prelim-I-Mathematics.pdf) | Foundations; analysis of one variable; linear algebra; analysis of several variables |
| [Preliminaries II: Probability and Statistics](notes/Prelim-II-Probability-and-Statistics.pdf) | Probability; statistical inference |

## How the volumes connect

The Preliminaries are published; the topic volumes are in preparation. An arrow points from a volume to a volume that builds on it.

```mermaid
flowchart TD
  P1["Preliminaries I<br/>Mathematics"]
  P2["Preliminaries II<br/>Probability and Statistics"]
  RFA["Real and<br/>Functional Analysis"]
  CFA["Complex and<br/>Fourier Analysis"]
  DE["Differential<br/>Equations"]
  NUM["Numerical<br/>Analysis"]
  OPT["Optimisation, Operations<br/>Research and Games"]
  STAT["Statistical Inference,<br/>Regression and Time Series"]
  ML["Machine<br/>Learning"]
  SPC["Stochastic Processes<br/>and Calculus"]
  FMC["Financial Markets and<br/>Corporate Finance"]
  INV["Investments and Quantitative<br/>Asset Management"]
  DER["Derivatives"]
  FIC["Fixed Income,<br/>Interest Rates and Credit"]
  P1 --> P2 & RFA & OPT
  P2 --> STAT & FMC
  RFA --> CFA
  CFA --> DE
  DE --> NUM & STAT
  OPT --> STAT
  STAT --> ML & SPC
  SPC --> INV & DER
  NUM --> DER
  FMC --> INV & FIC
  DER --> FIC
  classDef prelim fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef math fill:#EEEDFE,stroke:#534AB7,color:#26215C
  classDef fin fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
  class P1,P2 prelim
  class RFA,CFA,DE,NUM,OPT,STAT,ML,SPC math
  class FMC,INV,DER,FIC fin
```

## Reading the PDFs

Sections and results are numbered within each part. Every reference is a link, including references between volumes, which work when the PDFs are in the same folder.

## Copyright

© 2026 Samson LAM. All rights reserved.
