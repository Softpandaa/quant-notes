# Quant Notes

Study notes in mathematics, statistics and quantitative finance, written from the UG and PG courses I took. The notes are organised by topic. 

## Volumes

| Volume | Contents |
|---|---|
| [Preliminaries I-A: Mathematics](notes/Prelim-I-A-Mathematics.pdf) | Foundations; analysis of one variable |
| [Preliminaries I-B: Mathematics](notes/Prelim-I-B-Mathematics.pdf) | Linear algebra; analysis of several variables |
| [Preliminaries II: Probability and Statistics](notes/Prelim-II-Probability-and-Statistics.pdf) | Probability; statistical inference |
| [Real and Functional Analysis](notes/Real-and-Functional-Analysis.pdf) | Metric spaces; measure and integration; functional analysis |
| [Complex and Fourier Analysis](notes/Complex-and-Fourier-Analysis.pdf) | Complex analysis; Fourier analysis; further complex analysis |
| [Differential Equations](notes/Differential-Equations.pdf) | Ordinary differential equations; partial differential equations; appendix: differential forms and the generalised Stokes theorem |
| [Numerical Analysis](notes/Numerical-Analysis.pdf) | Equations and numerical linear algebra; approximation; numerical methods for differential equations |
| [Optimisation, Operations Research and Games](notes/Optimisation-Operations-Research-and-Games.pdf) | Linear programming and network flows; convex analysis and duality; optimisation algorithms; game theory |
| [Statistical Inference, Regression and Time Series](notes/Statistical-Inference-Regression-and-Time-Series.pdf) | Regression; nonparametric statistics; Bayesian inference; time series |
| [Machine Learning](notes/Machine-Learning.pdf) | Statistical learning theory; supervised learning methods; neural networks and deep learning; unsupervised, graphical, causal, text and reinforcement learning |
| [Stochastic Processes and Calculus](notes/Stochastic-Processes-and-Calculus.pdf) | Markov chains and Poisson processes; probability foundations and martingales; Brownian motion and Itô calculus; change of measure and risk-neutral pricing; simulation |
| [Financial Markets and Corporate Finance](notes/Financial-Markets-and-Corporate-Finance.pdf) | Financial markets, interest rates and securities; risk, return and asset pricing; forwards, futures and options; trading, financing and market structure; corporate finance; risk management, insurance and risk measures |
| [Investments and Quantitative Asset Management](notes/Investments-and-Quantitative-Asset-Management.pdf) | Securities, returns and preferences; portfolio theory and asset pricing; efficiency, valuation and performance; volatility, filtering and trading rules; alternative investments |
| [Derivatives](notes/Derivatives.pdf) | Forwards and futures; options without a model; pricing models; Greeks, hedging and option trading; volatility; exotic options and structured products; numerical methods |

```mermaid
flowchart TD
  P1A["Preliminaries I-A<br/>Mathematics"]
  P1B["Preliminaries I-B<br/>Mathematics"]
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
  P1A --> P1B
  P1B --> P2 & RFA & OPT
  P2 --> STAT
  RFA --> CFA
  CFA --> DE
  DE --> NUM & STAT
  OPT --> STAT
  STAT --> ML & SPC
  SPC --> FMC & INV & DER
  NUM --> DER
  FMC --> INV & DER & FIC
  DER --> FIC
  classDef prelim fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef math fill:#EEEDFE,stroke:#534AB7,color:#26215C
  classDef fin fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
  class P1A,P1B,P2 prelim
  class RFA,CFA,DE,NUM,OPT,STAT,ML,SPC math
  class FMC,INV,DER,FIC fin
```

## Copyright

© 2026 Samson LAM. All rights reserved.
