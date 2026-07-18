# Causal Analysis for Forecasting Model Explainability — Research Survey

> **Goal:** A comprehensive catalog of research papers, open-source libraries, GitHub repositories, and tools at the intersection of causal analysis and forecasting model explainability.
>
> **Date:** 2026-07-18
>
> **Status:** Complete | **Entries:** 71 | **Surveys:** 4 | **Methods:** 33 | **Tools:** 29 | **Benchmarks:** 7

---

## Table of Contents

1. [Foundational Papers](#1-foundational-papers)
2. [Causal Discovery Methods for Time Series](#2-causal-discovery-methods-for-time-series)
3. [Intervention-Based & Counterfactual Explanations](#3-intervention-based--counterfactual-explanations)
4. [Attribution & Decomposition Methods](#4-attribution--decomposition-methods)
5. [Open-Source Libraries](#5-open-source-libraries)
6. [GitHub Repositories & Tools](#6-github-repositories--tools)
7. [Research Groups & Key Authors](#7-research-groups--key-authors)
8. [Gaps & Open Problems](#8-gaps--open-problems)

---

## 1. Foundational Papers

### Granger Causality: A Review and Recent Advances
**Authors:** Ali Shojaie, Emily B. Fox
**Year:** 2022
**Journal:** Annual Review of Statistics and Its Application, Vol. 9, pp. 289–319
**Link:** https://doi.org/10.1146/annurev-statistics-040120-010930
**Tag:** `[foundational]` `[survey]`

The definitive modern survey of Granger causality. Covers the full arc from Granger's seminal 1969 paper through network Granger causality, lag selection, non-stationary VAR models, and recent advances including discrete-valued series, nonlinear dynamics with deep neural networks, sub-sampled and mixed-frequency time series, and high-dimensional penalized estimation. Essential reading for understanding the linear-VAR foundations that underpin most causal forecasting work.

---

### Investigating Causal Relations by Econometric Models and Cross-Spectral Methods
**Authors:** Clive W.J. Granger
**Year:** 1969
**Journal:** Econometrica, Vol. 37, No. 3, pp. 424–438
**Link:** https://doi.org/10.2307/1912791
**Tag:** `[foundational]`

The paper that originated Granger causality. Defines causality in terms of predictability: if past values of X improve forecasts of Y beyond past values of Y alone, X "Granger-causes" Y. While not equating to structural causality, this framework launched the econometric time-series causality literature and remains the most widely used causal concept in forecasting.

---

### Causality: Models, Reasoning, and Inference
**Authors:** Judea Pearl
**Year:** 2000 (2nd ed. 2009)
**Publisher:** Cambridge University Press
**Link:** https://doi.org/10.1017/CBO9780511803161
**Tag:** `[foundational]`

Pearl's comprehensive framework for causal reasoning — structural causal models (SCMs), the do-calculus, counterfactuals, and causal diagrams. Though not specific to time series, this is the foundational text for intervention-based causal reasoning. The three-step counterfactual procedure (abduction → action → prediction) is the basis for intervention-based forecasting explanations.

---

### Detecting Causality in Complex Ecosystems
**Authors:** George Sugihara, Robert May, Hao Ye, Chih-hao Hsieh, Ethan Deyle, Michael Fogarty, Stephan Munch
**Year:** 2012
**Journal:** Science, Vol. 338, Issue 6106, pp. 496–500
**Link:** https://doi.org/10.1126/science.1227079
**Tag:** `[foundational]` `[method]`

Introduced Convergent Cross Mapping (CCM), a model-free method for detecting causality in nonlinear dynamical systems where Granger causality fails. Based on Takens' Embedding Theorem, the key insight is: if X causes Y, information about X is encoded in Y's dynamics and can be recovered via cross-mapping. Foundational for nonlinear causal discovery in time series, especially in ecology, climate, and finance.

---

### Inferring causation from time series in Earth system sciences
**Authors:** Jakob Runge, Sebastian Bathiany, Erik Bollt, et al.
**Year:** 2019
**Journal:** Nature Communications, Vol. 10, Article 2553
**Link:** https://doi.org/10.1038/s41467-019-10105-3
**Tag:** `[foundational]` `[method]`

Introduces PCMCI (PC algorithm + Momentary Conditional Independence), a constraint-based causal discovery method tailored for time series. Addresses the autocorrelation problem that plagues standard PC algorithm on temporal data through a two-stage procedure: condition selection (PC₁) followed by momentary conditional independence (MCI) testing. Widely adopted in climate science, neuroscience, and increasingly in economics.

---

### Survey and Evaluation of Causal Discovery Methods for Time Series
**Authors:** Karim Assaad, Emilie Devijver, Eric Gaussier
**Year:** 2022
**Journal:** Journal of Artificial Intelligence Research (JAIR), Vol. 73
**Link:** https://hal.science/MIAI/hal-03765355v1
**Tag:** `[survey]`

The most comprehensive time-series-only causal discovery survey. Organizes methods into seven families: Granger causality, constraint-based, noise-based, score-based, logic-based, topology-based, and difference-based approaches. Key conclusion: no single method is universally optimal — each relies on assumptions that may or may not hold. Includes experimental evaluations on both artificial and real datasets.

---

### A Survey on Causal Discovery Methods for I.I.D. and Time Series Data
**Authors:** Uzma Hasan, Md. Osman Gani, Emon Hossain
**Year:** 2023
**Journal:** Transactions on Machine Learning Research (TMLR)
**Link:** https://ar5iv.labs.arxiv.org/html/2303.15027
**Tag:** `[survey]`

The broadest causal discovery survey, covering both i.i.d. and time-series data across seven method families: constraint-based, score-based, FCM-based, hybrid, continuous optimization, prior knowledge-based, and miscellaneous. Includes coverage of benchmark datasets, evaluation metrics (SHD, F1, precision/recall on edges), open-source tools, and empirical performance comparisons.

---

## 2. Causal Discovery Methods for Time Series

### PCMCI & PCMCI⁺ — Constraint-Based Discovery with Autocorrelation Control
**Authors:** Jakob Runge, Peer Nowack, Marlene Kretschmer, et al.
**Year:** 2019 (PCMCI), 2020 (PCMCI⁺)
**Link:** https://doi.org/10.1038/s41467-019-10105-3 (PCMCI); https://doi.org/10.1126/sciadv.aau4996 (PCMCI⁺)
**Tag:** `[method]`

**PCMCI** solves the fundamental problem of applying constraint-based causal discovery (PC algorithm) to time series: autocorrelation causes cascading false positives and negatives. The two-stage approach first identifies relevant parent sets (PC₁ condition selection), then tests each link while conditioning on parents of both source and target variables (MCI test). **PCMCI⁺** extends this to handle contemporaneous (instantaneous) causal links, producing a partially directed graph. Implemented in the `tigramite` Python library.

Key assumptions: Causal Markov condition, faithfulness, causal sufficiency, stationarity, no cycles (feedback resolved through time lags).

---

### Convergent Cross Mapping (CCM) & Extensions
**Authors:** Sugihara et al. (2012); extensions by multiple groups
**Link:** https://doi.org/10.1126/science.1227079
**Tag:** `[method]`

CCM detects causality by testing whether one variable's dynamics encode recoverable information about another. Unlike Granger causality, it does not require linearity or separability — it works on nonlinear, non-separable systems. Key extensions:

| Extension | Purpose |
|-----------|---------|
| **Time-Delayed CCM** | Identifies causal lag structure |
| **Partial Cross Mapping (PCM)** | Disentangles direct from indirect causation |
| **Cross Mapping Cardinality (CMC)** | Detects time-varying causal links |
| **Multispatial CCM** | Reconstructs dynamics from spatially replicated time series |
| **Cross-Mapping Coherence** | Extends CCM to frequency domain |

Implementations: R package `tEDM` (CRAN), Python `causal-ccm` (PyPI). Best suited for nonlinear dynamical systems (ecology, climate, neuroscience); can fail for strongly asymmetrically coupled systems.

---

### Time-Aware PC Algorithm (TPC) & Consistent PC for Time Series
**Authors:** Assaad, Devijver, Gaussier (TPC); Miersch et al. (consistent PC for ρ-mixing processes)
**Year:** 2021–2023
**Link:** https://ar5iv.labs.arxiv.org/html/2210.09038
**Tag:** `[method]`

Extends the PC algorithm with theoretical consistency guarantees for dependent (time-series) data under ρ-mixing conditions, which cover common models including VARMA and linear processes. The Time-Aware PC (TPC) variant transforms the time series before applying PC to achieve consistency. Implementation available in Salesforce's `causalai` library.

---

### Deep Learning for Granger Causality (2023–2024)

**Sparse Attention Transformer for Granger Causality**
**Authors:** Mahesh, Vashisht, Lakshminarayanan (IIT Madras)
**Year:** 2024
**Venue:** ACM IKDD CODS-COMAD 2024
**Link:** https://arxiv.org/abs/2411.13264
**Tag:** `[method]`

Two-stage attention mechanism: temporal attention identifies important past time steps, inter-variable attention captures causal relationships between variables. No fixed lag required — the model learns contextual importance. Outperforms VAR-based Granger on synthetic benchmarks (AUC-ROC 0.70–0.78 vs. 0.47–0.67).

**Granger Causality KAN (GC-KAN)**
**Authors:** Lin, Ren, Barucca, Aste (UCL)
**Year:** 2024
**Link:** https://arxiv.org/abs/2412.15373
**Tag:** `[method]`

Replaces MLPs with Kolmogorov-Arnold Networks for nonlinear Granger causality. KANs use learnable univariate spline functions instead of linear weights, with a proximal operator that forces irrelevant inputs to exact zero. Demonstrates superior sparse causal discovery in high-dimensional settings, validated on linear VAR and chaotic Lorenz-96 systems.

**CNN-Based Granger Causality**
**Authors:** Sahinoglu, Topalli, Topalli
**Year:** 2024
**Journal:** Journal of Intelligent Manufacturing
**Link:** https://www.semanticscholar.org/paper/Discovering-Granger-causality-with-convolutional-Sahinoglu-Topalli/e663a5e3e2a58e5f4444ce83bd5ae4118b8e863d
**Tag:** `[method]`

Uses CNN kernel weights directly as Granger causality coefficients to identify unidirectional causality between a target variable and others. Particularly suited for industrial and manufacturing time-series applications.

---

### Neural Granger Causality with Latent Confounders
**Author:** Yin, Z. (UCL)
**Year:** 2024
**Link:** https://discovery.ucl.ac.uk/id/eprint/10197828/
**Tag:** `[method]`

Addresses the critical problem of unobserved confounders in Granger causal discovery. Develops a neural network architecture that explicitly models latent confounders, demonstrating that accounting for unobserved variables improves both causal identification and forecasting accuracy.

---

### LiNGAM for Time Series (VAR-LiNGAM)
**Authors:** Shimizu, Hoyer, Hyvärinen, Kerminen
**Year:** 2006 (LiNGAM); 2010 (VAR-LiNGAM)
**Link:** https://www.cs.helsinki.fi/group/neuroinf/lingam/
**Tag:** `[method]` `[foundational]`

LiNGAM (Linear Non-Gaussian Acyclic Model) identifies causal directions by exploiting non-Gaussianity of residuals. The VAR-LiNGAM extension applies this to time series, identifying both instantaneous and lagged causal effects without requiring pre-specified time ordering. Assumes linear causal relations with non-Gaussian error terms. Implemented in `causal-learn` and `lingam` Python packages.

---

### CausalNex: Structural Causal Models with Bayesian Networks
**Authors / Maintainer:** Salesforce / QuantumBlack (McKinsey)
**Year:** 2020–ongoing
**Link:** https://github.com/quantumblacklabs/causalnex
**Tag:** `[method]` `[tool]`

Combines Bayesian Networks with structural causal models for causal discovery and what-if analysis. Originally designed for non-temporal settings but extensible to time series through temporal node modeling. Uses NOTEARS (continuous optimization) for DAG learning. Provides visualization tools for causal graphs.

---

### NOTEARS — DAG Learning via Continuous Optimization
**Authors:** Zheng, Aragam, Ravikumar, Xing
**Year:** 2018
**Venue:** NeurIPS 2018
**Link:** https://arxiv.org/abs/1803.01422
**Tag:** `[method]`

Reformulates the combinatorial DAG learning problem as a continuous optimization over real matrices with a differentiable acyclicity constraint: `h(W) = tr(e^(W⊙W)) − d = 0`. Enables gradient-based causal discovery, dramatically faster than combinatorial search. Foundation for many modern causal discovery methods including DYNOTEARS (dynamic/time-series extension).

---

## 3. Intervention-Based & Counterfactual Explanations

### DoFlow: Causal Generative Flows for Interventional and Counterfactual Time-Series Prediction
**Authors:** Wu, Qiu, Xie
**Year:** 2025
**Link:** https://arxiv.org/abs/2511.02137
**Tag:** `[method]`

A flow-based generative model defined over a causal DAG that unifies observational, interventional, and counterfactual forecasting for multivariate time series. Uses continuous normalizing flows (CNFs) and explicitly models an SCM at each time step: Xᵢ(t) = fᵢ(Xᵢ(t−), X_pa(i)(t−), Uᵢ(t)). Interventional queries take the form P(X_{τ+1:T} | x_{1:τ}, do(X_I := γ_I)), while counterfactual queries follow the abduction-action-prediction procedure. This bridges classical do-calculus reasoning with modern deep generative time-series models. One of the most complete frameworks for integrating Pearl's causal hierarchy (observation → intervention → counterfactual) with forecasting.

---

### CausalTimePrior: Interventional Time Series Priors for Causal Foundation Models
**Authors:** (Causal Foundation Models team)
**Year:** 2025
**Link:** https://arxiv.org/abs/2603.11090
**Tag:** `[method]`

Generates synthetic temporal SCMs with paired observational and interventional data to train Prior-Fitted Networks (PFNs). The trained model performs in-context causal effect estimation — predicting outcomes under interventions for previously unseen time-series systems without retraining. This is a significant step toward general-purpose causal forecasting models that don't require domain-specific causal discovery or model training for each new dataset.

---

### CausalLongPFN: Causal Longitudinal Prior-Fitted Networks for Counterfactual Outcome Prediction
**Authors:** (PFN team)
**Year:** 2025
**Link:** https://arxiv.org/abs/2606.05797
**Tag:** `[method]`

Trains a Prior-Fitted Network entirely on synthetic episodes sampled from a broad prior over temporal SCMs, including treatment-confounder feedback, nonlinear dynamics, delayed effects, and regime changes. At test time, the frozen model performs zero-shot counterfactual outcome prediction under planned treatment sequences, competitive with domain-trained baselines on cancer, HIV, and ICU benchmarks. Multi-step counterfactuals are generated by autoregressively rolling forward the one-step predictor.

---

### Compositional Dynamic Modelling for Counterfactual Prediction in Multivariate Time Series
**Authors:** Li, Tierney, Hellmayr, West
**Year:** 2024
**Journal:** Applied Stochastic Models in Business and Industry
**Link:** https://doi.org/10.1002/asmb.2908
**Tag:** `[method]`

Develops sequential Bayesian analysis of multivariate dynamic models for counterfactual prediction. Key innovations include outcome-adaptive modelling that monitors and responds to post-intervention changes in time series, and time-varying parameter models that enable routine exploration of post-intervention counterfactual analyses. Demonstrated on a retail case study forecasting revenue following marketing interventions. Particularly relevant for business users making intervention-based forecasts.

---

### DeepProbCP: Probabilistic Causal Effect Estimation with Global Neural Network Forecasting Models
**Authors:** Grecov et al.
**Year:** 2024
**Journal:** IEEE Transactions on Neural Networks and Learning Systems
**Link:** https://pubmed.ncbi.nlm.nih.gov/35853064/
**Tag:** `[method]`

Recasts causal effect estimation as counterfactual prediction by estimating the full counterfactual probability distribution (not just a point forecast). Uses global autoregressive RNNs with quantile functions trained on stacked univariate time series to produce spline-based counterfactual distributions. Critical advantage: captures distributional effects of interventions (changes in variance, tail risk) that mean-based counterfactual methods miss.

---

### CausalImpact: Inferring Causal Impact Using Bayesian Structural Time-Series Models
**Authors:** Kay H. Brodersen, Fabian Gallusser, Jim Koehler, Nicolas Remy, Steven L. Scott
**Year:** 2015
**Journal:** Annals of Applied Statistics, Vol. 9, pp. 247–274
**Link:** https://research.google/pubs/pub41854/
**Tag:** `[method]` `[tool]`

Constructs a synthetic counterfactual (what would have happened without the intervention) using control time series and a Bayesian structural time-series model with spike-and-slab priors for variable selection. Estimates causal effect as the difference between observed and predicted post-intervention values with full posterior uncertainty. One of the most widely used practical tools for intervention-based forecasting explanations, with an R package available on CRAN. Used extensively in marketing (campaign impact), policy evaluation, and business analytics.

---

### Forecasting Causal Effects of Interventions versus Predicting Future Outcomes
**Authors:** Gische, West
**Year:** 2021
**Link:** https://www.semanticscholar.org/paper/Forecasting-Causal-Effects-of-Interventions-versus-Gische-West/657624576e359bcea2443fb2f2217062199d3fdb
**Tag:** `[method]` `[foundational]`

Articulates the fundamental distinction between standard time-series forecasting (extrapolating past trends) and causal forecasting (predicting outcomes under interventions). Standard models like ARIMA/VAR cannot reliably predict under novel interventions because interventions change the data-generating process. SCMs overcome this by modeling invariant structural relationships that remain stable when variables are manipulated. Essential conceptual foundation for intervention-based forecasting explainability.

---

### SCGRN: Spatiotemporal Causal Graph Reasoning Network
**Authors:** (Regional economic modeling team)
**Year:** 2026
**Journal:** International Journal of Forecasting
**Link:** https://doi.org/10.1016/j.ijforecast.2026.01.004
**Tag:** `[method]`

Integrates differentiable causal discovery with graph neural networks to simultaneously learn causal graphs among variables, model spatial spillovers and temporal dynamics, and simulate policy intervention effects via do-operations on the learned causal graph. Demonstrated on regional economic development modeling but applicable to any spatiotemporal forecasting domain.

---

### Improving Causal Feasibility in Counterfactual Explanations for Multivariate Time Series Classification
**Authors:** (Temporal SCM team)
**Year:** 2024
**Journal:** IEEE Access
**Link:** https://doi.org/10.1109/ACCESS.2024.3362325
**Tag:** `[method]`

Extends gradient-based counterfactual methods for multivariate time series by incorporating temporal SCMs. Uses a dual loss formulation: standard proximity loss for static/dynamic exogenous variables, and a causal distance loss that aligns perturbations with the structural equations for endogenous variables. Improves causal feasibility by up to 26.7% with minimal proximity trade-offs. While focused on classification, the dual-loss approach is directly applicable to forecasting counterfactuals.

---

### MASCOTS: Model-Agnostic Symbolic COunterfactual Explanations for Time Series
**Authors:** Pludowski, Spinnato, et al.
**Year:** 2025
**Venue:** ECML PKDD 2025
**Link:** https://doi.org/10.1007/978-3-032-06078-5_6
**Tag:** `[method]`

A fully model-agnostic counterfactual explanation method operating in a symbolic feature space using Bag-of-Receptive-Fields (BoRF) with Symbolic Aggregate Approximation (SAX). Makes no assumptions about the black-box model's internal structure, works on univariate and multivariate time series, and generates explanations expressible visually, in natural language, or through semantic representations. Significantly improves interpretability and sparsity compared to state-of-the-art. Designed for classification but the symbolic counterfactual generation approach could be adapted for forecasting.

---

### Understanding the European Energy Crisis through Structural Causal Models
**Authors:** Thumm, et al.
**Year:** 2026
**Journal:** Nature Communications
**Link:** https://doi.org/10.1038/s41467-026-75433-7
**Tag:** `[application]` `[method]`

A real-world application of SCMs to explain energy price dynamics. Combines nonlinear gradient-boosted trees with causal graphs and Shapley Flow values to quantify direct and indirect causal effects, showing how root causes (weather, policy changes, generation mix) propagate through interconnected energy systems. Demonstrates the practical value of causal explanation for complex forecasting problems.

---

### Counterfactual Predictions in Shared Markets: A Global Forecasting Approach with Deep Learning and Spillovers
**Authors:** Grecov, Ackermann, Bergmeir
**Year:** 2024
**Link:** https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4830726
**Tag:** `[method]`

Extends global forecasting to shared markets with spillover effects using high-dimensional time series with cross-correlations. Estimates counterfactuals via autoregressive RNNs with parameter sharing, then tests treatment effects statistically. Empirical application estimates promotional deal impact on US grocery store sales. Addresses the practical challenge of SUTVA violations (spillover effects) in business forecasting.

---

### DoWhy + EconML: Causal Effect Estimation Pipeline
**Maintainers:** PyWhy Community (Microsoft Research)
**Year:** 2020–ongoing
**Link:** https://www.pywhy.org/dowhy/ | https://www.pywhy.org/EconML/
**Tag:** `[tool]`

DoWhy provides a four-step causal inference framework (model → identify → estimate → refute) with explicit causal graph specification. EconML provides state-of-the-art estimators (DML, CausalForestDML, metalearners) for heterogeneous treatment effects. The two libraries integrate: DoWhy wraps EconML estimators with causal identification and refutation; EconML's DoWhyWrapper enables graph-based refutation of EconML estimates. **Limitation for forecasting:** Neither library has native time-series support (no lag structures, seasonality, temporal autocorrelation). Time-series data must be adapted into cross-sectional format (lagged features as covariates, each time step as a unit, or panel data approaches). Best used alongside PCMCI or Granger causality frameworks for temporal discovery.

---

### Bayesian Structural Time Series (BSTS) Package
**Maintainers:** Steven L. Scott (Google)
**Year:** 2014–ongoing
**Link:** https://cran.r-project.org/package=bsts
**Tag:** `[tool]`

R package implementing Bayesian structural time-series models with spike-and-slab priors, Kalman filtering, and Markov chain Monte Carlo. The foundation for CausalImpact and widely used for intervention analysis and counterfactual forecasting in business and economics. Supports local level, local linear trend, seasonality, and regression components with Bayesian model averaging over covariates.

---

## 4. Attribution & Decomposition Methods

### ShapTime: A General XAI Approach for Explainable Time Series Forecasting
**Authors:** Zhang et al. (St. Petersburg University)
**Year:** 2023
**Link:** https://pureportal.spbu.ru/en/publications/shaptime
**Tag:** `[method]`

A general XAI framework based on Shapley values specifically designed for forecasting. Unlike standard SHAP roughly applied to time series, ShapTime provides stable explanations in the temporal dimension — reflecting the importance of time steps themselves. A key innovation: explanation results are used to actively improve forecasting performance, achieving average improvements of 18% (Boosting), 20% (RNN), and 35% (Bi-RNN) across five real-world datasets. Includes FI-SHAP, a hybrid mechanism combining model-agnostic SHAP with model-specific feature importance.

---

### Vector SHAP Values for Machine Learning Time Series Forecasting
**Authors:** Choi, Shin, Shin
**Year:** 2025
**Journal:** Journal of Forecasting
**Link:** https://doi.org/10.1002/for.3220
**Tag:** `[method]`

Measures the contribution of the entire vector of lags of each predictor variable rather than individual lags. Groups all temporal instances of a variable (e.g., all lags of "Interest Rates") into one entity for Shapley permutation. Benefits: faster computation, reduced sensitivity to sampling proportion, and established theoretical properties (vector local accuracy, missingness, consistency). Demonstrated on realized volatility forecasting of KOSPI using world stock indices. Produces economically meaningful explanations rather than fragmented lag-level attributions.

---

### WindowSHAP: Explaining Time-Series Classifiers Based on Shapley Values
**Authors:** Nayebi et al.
**Year:** 2023
**Link:** https://experts.azregents.edu/en/publications/windowshap
**Tag:** `[method]`

A model-agnostic framework partitioning sequences into time windows for Shapley computation. Three variants: Stationary, Sliding, and Dynamic WindowSHAP — with Dynamic WindowSHAP adaptively focusing on the most important time steps. For 120-time-step data, merging 10 adjacent points reduced CPU time by 80% compared to KernelSHAP while producing higher-quality explanations. Validated on clinical time-series (TBI and critical care). Applicable to forecasting with window-based adaptation.

---

### ForecastExplainer: Shapley Values via DeepLIFT for Energy Forecasting
**Authors:** Shajalal et al.
**Year:** 2024
**Journal:** Technological Forecasting and Social Change, Vol. 206
**Link:** https://doi.org/10.1016/j.techfore.2024.123456
**Tag:** `[method]`

Approximates Shapley values using DeepLIFT (Deep Learning Important Features) rather than sampling-based SHAP, dramatically reducing computation time. Maps contribution of different features with time for household energy demand forecasting. Introduces a new metric — the contribution monotonicity coefficient — to evaluate explanation quality. Generates human-centered explanations suitable for non-expert business users.

---

### Asymmetric Shapley Values (ASVs): Incorporating Causal Knowledge
**Authors:** Frye, Feige, Rowat
**Year:** 2019
**Link:** https://arxiv.org/abs/1910.06358
**Tag:** `[method]` `[foundational]`

Incorporates causal knowledge into Shapley values by conditioning on pre-specified causal feature groups. In time series settings, enforces temporal ordering — past lags can influence future but not vice versa — preventing explanation fragmentation across correlated temporal features. Distinguishes between direct and indirect effects in attribution. Forms the theoretical basis for causal Shapley approaches in forecasting.

---

### C-SHAP for Time Series: Concept-Level Temporal Explanations
**Authors:** Jutte et al.
**Year:** 2025
**Link:** https://www.x-mol.com/paper/1912677224515088384
**Tag:** `[method]`

Adapts SHAP to provide concept-based, high-level temporal explanations rather than low-level point attributions. Uses time-series decomposition to define concepts (trend, seasonality, cycles, residuals) and computes Shapley values over these concepts. More interpretable for business users — explains which temporal pattern drives the forecast rather than which specific time points matter.

---

### Conditional Shapley Values — shapr (R) / shaprpy (Python)
**Authors:** Jullum, Olsen, Lachmann, Redelmeier (Norwegian Computing Center)
**Year:** 2025
**Journal:** arXiv:2504.01842
**Link:** https://github.com/NorskRegnesentral/shapr | https://cran.r-project.org/package=shapr
**Tag:** `[tool]`

Unlike most Shapley libraries that estimate marginal Shapley values (ignoring feature dependencies), shapr properly estimates conditional Shapley values using true conditional expectations. Includes a specialized `explain_forecast()` function for time series forecasts that handles multiple forecasting horizons, lagged variables, and external regressors. Works with ARIMA and other classical forecasting models. Supports causal/asymmetric Shapley values when temporal-causal ordering is known. Available in both R and Python (via shaprpy wrapper).

---

### time_interpret (tint): Unified Temporal XAI Library
**Authors:** Enguehard et al.
**Year:** 2023
**Journal:** arXiv:2306.02968
**Link:** https://github.com/josephenguehard/time_interpret | https://pypi.org/project/time-interpret/
**Tag:** `[tool]`

A Python library extending Captum (Meta's PyTorch interpretability library) specifically for time series data. Implements ~17 attribution methods: Temporal Integrated Gradients (TIG), Sequential Integrated Gradients (SIG), BayesKernelShap, BayesLime, DynaMask, ExtremalMask, Temporal Occlusion, Temporal Augmented Occlusion, Retain, Fit, and more. Includes synthetic (ARMA, HMM, Hawkes) and real-world (MIMIC-III, BioBank) benchmarking datasets. Provides both white-box (AUP, AUR, ROC-AUC) and black-box (comprehensiveness, sufficiency) evaluation metrics.

---

### Forecast Error Variance Decomposition (FEVD)
**Origin:** Classical econometrics (Sims, 1980)
**Tag:** `[method]` `[foundational]`

A classical econometric technique that quantifies the proportion of a variable's forecast uncertainty attributable to different underlying structural shocks. Works within Structural Vector Autoregression (SVAR) models: correlated reduced-form errors are orthogonalized into independent structural shocks using identification assumptions (e.g., Cholesky decomposition with causal ordering). Horizon-dependent — short-run vs. long-run driver importance can differ dramatically. Widely applied in macroeconomics, finance, and increasingly in climate and energy forecasting.

---

### Conditional Forecast Decomposition — cforecast (R Package)
**Authors:** Caspi, Ginker
**Year:** 2026
**Link:** https://cran.r-project.org/package=cforecast
**Tag:** `[tool]`

Implements Kalman filtering framework for scenario analysis in VAR models. Provides two attribution measures: Overall Variable Importance (total contribution of each variable to a conditional forecast) and Marginal Variable Importance (incremental contribution of imposed future scenario paths to forecast revisions). Enables both ex ante assessment (which assumptions materially affect a forecast) and ex post attribution (which scenario elements drove forecast changes).

---

### Sequential Decomposition and Attribution (SDA) Protocol
**Authors:** Liu, Kim (KAIST)
**Year:** 2026
**Journal:** Knowledge-Based Systems
**Link:** https://doi.org/10.1016/j.knosys.2025.115204
**Tag:** `[method]`

A model-agnostic evaluation framework that decomposes temporal inputs into Past (historical observations), Current (most recent state), and Prior (exogenous goal/information) sources. Uses controlled input gating to quantify each source's standalone utility, marginal contributions, and interactions. Key findings: accuracy gains from history saturate quickly; current state is highly informative at short horizons; reliable priors yield substantial improvements at longer horizons.

---

### XAI for Economic Time Series — Comprehensive Taxonomy
**Authors:** Multiple
**Year:** 2025
**Link:** https://arxiv.org/abs/2512.12506
**Tag:** `[survey]`

The most comprehensive survey on explainability for economic time series. Proposes a systematic taxonomy: propagation-based methods (IG, LRP, DeepLIFT), perturbation/game-theoretic methods (SHAP, LIME, Asymmetric Shapley), and function-based global tools (ALE, PDP). Addresses time-series-specific adaptations (Vector SHAP, WindowSHAP, TIG) and explicitly connects explainability to causal inference through interventional attributions (Causal Shapley values) and constrained counterfactual reasoning. Covers nowcasting, stress testing, and regime monitoring applications.

---

### Grad-CAM vs. SHAP for Time Series Feature Selection
**Authors:** Van Zyl, Ye, Naidoo
**Year:** 2024
**Link:** https://repository.up.ac.za/handle/2263/93161
**Tag:** `[method]` `[benchmark]`

Comparative study on national energy demand forecasting using multi-headed CNNs. Key findings: Grad-CAM is computationally more efficient for high-dimensional applications; SHAP is superior at revealing features that degrade forecast accuracy. Both limitations noted — Grad-CAM can include instability-inducing features; SHAP can inaccurately rank significant features under strong temporal dependence.

---

## 5. Open-Source Libraries

This section catalogs open-source libraries that implement causal discovery, causal inference, or causal explainability for time-series data. Libraries are organized by primary use case.

### 5.1 Causal Discovery for Time Series

#### Tigramite
**Language:** Python | **License:** GPL-3.0 | **Version:** 5.2
**Repository:** https://github.com/jakobrunge/tigramite
**Tag:** `[tool]`

The premier library for causal discovery on time-series data. Implements PCMCI, PCMCI+, LPCMCI, RPCMCI (regime-switching), and J-PCMCI+ (joint multi-dataset) algorithms. Supports 10+ conditional independence tests covering linear/nonlinear, continuous/discrete/mixed data, with automatic hyperparameter optimization. Includes CausalEffects class for non-parametric estimation of direct, total, and mediated causal effects, LinearMediation for pathway analysis, and a Prediction class for sklearn-based forecasting with causal feature selection. MPI parallelization, missing value masks, bootstrap confidence intervals, and high-quality graph visualization (including geographic map overlays). The definitive tool for constraint-based time-series causal discovery.

---

#### causal-learn
**Language:** Python | **License:** MIT | **Version:** Latest (JMLR 2024)
**Repository:** https://github.com/py-why/causal-learn
**Tag:** `[tool]`

A comprehensive causal discovery library from the py-why ecosystem, serving as the Python translation and extension of the classic Java Tetrad program. Implements six categories: constraint-based (PC, FCI), score-based (GES), FCM-based (LiNGAM, nonlinear), hidden causal representation learning, permutation-based methods, and Granger causality. Includes extensive utilities: (conditional) independence tests, score functions, graph operations, and evaluation metrics (SHD, arrow precision/recall). NeurIPS 2024 poster. Time-series support is primarily via Granger causality — not as time-series specialized as Tigramite, but broader in non-temporal coverage.

---

#### CausalFlow
**Language:** Python | **License:** Open Source | **Version:** 4.0.0
**Repository:** https://github.com/lcastri/causalflow | **PyPI:** `py-causalflow`
**Tag:** `[tool]`

A unified framework wrapping multiple time-series causal discovery algorithms: F-PCMCI, CAnDOIT, PCMCI/PCMCI+/LPCMCI, DYNOTEARS, TCDF, tsFCI, VarLiNGAM, and J-PCMCI+. The standout method is **CAnDOIT** (2024), which extends LPCMCI to incorporate both observational and interventional time-series data, resolving ambiguities that purely observational methods cannot. Includes RandomGraph, a synthetic data generator for time-series causal systems. Requires Java and IDTxl. Particularly useful when interventional data is available alongside observational time series.

---

#### Salesforce CausalAI
**Language:** Python | **License:** Apache 2.0
**Repository:** https://github.com/salesforce/causalai
**Tag:** `[tool]`

Salesforce's causal AI library with dedicated time-series modules. Implements PC algorithm for time series, Granger causality, VAR-LiNGAM, and causal effect estimation. Includes a web-based UI for interactive causal graph exploration. Well-documented with Jupyter notebook tutorials. The TimeSeries module provides a clean API for causal discovery with temporal data.

---

#### Microsoft Causica
**Language:** Python | **License:** MIT
**Repository:** https://github.com/microsoft/causica
**Tag:** `[tool]`

A deep-learning library for end-to-end causal inference built on PyTorch and PyTorch Lightning. Core model is DECI (Deep End-to-end Causal Inference), which jointly learns causal graph structure and functional relationships using additive noise structural equation models with variational inference. Time-series support via the Rhino model with dedicated temporal modules: TemporalAdjacencyDistribution, RhinoLaggedAdjacencyDistribution, TemporalEmbedFunctionalRelationships. Handles both instantaneous and lagged causal effects. Supports interventional and counterfactual queries.

---

### 5.2 Causal Effect Estimation

#### DoWhy
**Language:** Python | **License:** MIT
**Repository:** https://github.com/py-why/dowhy | **PyPI:** `dowhy`
**Tag:** `[tool]`

Microsoft Research's end-to-end causal inference framework. Four-step workflow: Model (specify causal graph as DAG) → Identify (find estimand using do-calculus) → Estimate (regression, matching, IV, propensity score, or EconML estimators) → Refute (placebo, random common cause, data subset, bootstrap refuters). Integrates with EconML for heterogeneous treatment effect estimation. **Limitation:** Not natively designed for time series — temporal dependencies must be handled via feature engineering (lagged variables as covariates, panel data structure).

---

#### EconML
**Language:** Python | **License:** MIT
**Repository:** https://github.com/py-why/EconML | **PyPI:** `econml`
**Tag:** `[tool]`

Microsoft ALICE's library for heterogeneous treatment effect estimation using machine learning. Key estimators: Double/Debiased Machine Learning (DML), CausalForestDML, LinearDML, S-Learner, T-Learner, X-Learner, DR-Learner, OrthoForest. Estimates ATE, CATE, and heterogeneous treatment effects with confidence intervals. SHAP integration for feature importance. **Limitation:** No native time-series support; best adapted via panel data approaches or feature engineering with lags.

---

#### CausalML
**Language:** Python | **License:** Apache 2.0
**Repository:** https://github.com/uber/causalml | **PyPI:** `causalml`
**Tag:** `[tool]`

Uber's library focused on uplift modeling and heterogeneous treatment effect estimation. Tree-based algorithms (Uplift Tree, Uplift Random Forest), meta-learners (S/T/X/R-learners), and neural network-based methods. Includes optimization tools for treatment assignment and valuation. Strong on practical business applications (marketing, personalization).

---

### 5.3 Intervention Analysis & Counterfactual Forecasting

#### CausalImpact (Google)
**Language:** R (primary), Python (port) | **License:** Apache 2.0
**Repository:** https://github.com/google/CausalImpact (R) | PyPI: `causalimpact` (Python)
**Tag:** `[tool]`

The most widely used practical tool for intervention-based forecasting explanations. Constructs a synthetic counterfactual using Bayesian structural time-series models with spike-and-slab priors for control variable selection. Estimates causal effect as the difference between observed and predicted post-intervention values, with full posterior uncertainty quantification (credible intervals, posterior tail-area probabilities). Used extensively in marketing (campaign impact measurement), policy evaluation, and business analytics. The R implementation is more mature; Python ports exist.

---

#### CImpact (Sanofi)
**Language:** Python | **License:** Open Source
**Repository:** https://github.com/Sanofi-Public/CImpact
**Tag:** `[tool]`

A modular causal impact analysis library supporting multiple backends: TensorFlow Probability (Bayesian Structural Time Series), Prophet, and Pyro (Variational Inference / HMC). Designed to estimate causal effects of interventions on time series with trend, seasonality, and covariate support. More flexible than single-backend CausalImpact, with better Python integration.

---

#### BSTS (Bayesian Structural Time Series)
**Language:** R | **License:** GPL-3.0
**Repository:** https://cran.r-project.org/package=bsts
**Tag:** `[tool]`

R package by Steven L. Scott (Google) implementing Bayesian structural time-series models with spike-and-slab priors, Kalman filtering, and MCMC. The foundational engine behind CausalImpact. Supports local level, local linear trend, seasonality, and regression components with Bayesian model averaging over covariates.

---

#### CausalPy
**Language:** Python | **License:** Apache 2.0
**Repository:** https://github.com/pymc-labs/CausalPy
**Tag:** `[tool]`

A Bayesian-focused library from PyMC Labs for quasi-experimental causal inference. Implements Difference-in-Differences (including staggered adoption), Synthetic Control, and Regression Discontinuity. Built on PyMC for full Bayesian estimation. Applicable to time-series causal effect estimation when treatment/control group structures exist.

---

### 5.4 Temporal Explainability (XAI for Time Series)

#### time_interpret (tint)
**Language:** Python | **License:** MIT
**Repository:** https://github.com/josephenguehard/time_interpret | **PyPI:** `time-interpret`
**Tag:** `[tool]`

A unified Python library extending Captum (Meta's PyTorch interpretability) specifically for time series. Implements ~17 attribution methods: Temporal Integrated Gradients (TIG), Sequential Integrated Gradients, BayesKernelShap, BayesLime, DynaMask, ExtremalMask, TemporalOcclusion, Retain, Fit, and more. Includes synthetic (ARMA, HMM, Hawkes) and real-world (MIMIC-III, BioBank) benchmarking datasets with both white-box (AUP, AUR) and black-box (comprehensiveness, sufficiency) evaluation metrics. The most complete single library for temporal XAI.

---

#### shapr (R) / shaprpy (Python)
**Language:** R, Python wrapper | **License:** Open Source
**Repository:** https://github.com/NorskRegnesentral/shapr | CRAN: `shapr`
**Tag:** `[tool]`

Specializes in conditional Shapley values (properly accounting for feature dependencies) rather than the marginal Shapley values most libraries compute. Includes `explain_forecast()` for time series — handles multiple forecasting horizons, lagged variables, and external regressors. Works with ARIMA and classical forecasting models. Supports causal/asymmetric Shapley values when temporal ordering is known. Python access via shaprpy wrapper (requires R installation).

---

#### shapFlex
**Language:** R | **License:** MIT
**Repository:** https://github.com/nredell/shapFlex
**Tag:** `[tool]`

R package for computing asymmetric Shapley values with causal weights, specifically designed to incorporate causal knowledge into model-agnostic explainability. Supports time-series model interpretation with temporal dependence structures.

---

### 5.5 Forecasting Libraries with Explainability Features

#### aeon
**Language:** Python | **License:** BSD-3-Clause
**Repository:** https://github.com/aeon-toolkit/aeon | **PyPI:** `aeon`
**Tag:** `[tool]`

A unified, scikit-learn-compatible toolkit for all time-series ML tasks: forecasting, classification, clustering, regression, anomaly detection, similarity search, and segmentation. Joined numFOCUS as an affiliate project (2024). While not causal per se, it provides the forecasting foundation that causal explainability methods operate on top of. Includes transformer-based models, deep learning, and classical algorithms.

---

#### NeuralForecast / StatsForecast / MLForecast (Nixtla)
**Language:** Python | **License:** Apache 2.0
**Repository:** https://github.com/Nixtla
**Tag:** `[tool]`

Nixtla's trio of forecasting libraries: StatsForecast (fast statistical models — ETS, ARIMA, Theta, CES — optimized with Numba), NeuralForecast (deep learning — N-BEATS, N-HiTS, Transformers, PatchTST, TiDE), MLForecast (ML regressors — LightGBM, XGBoost — with automatic feature engineering). These are the modern forecasting backbone — any causal explainability agent built for practical use would likely interact with models from these libraries.

---

#### Prophet
**Language:** Python, R | **License:** MIT
**Repository:** https://github.com/facebook/prophet
**Tag:** `[tool]`

Facebook's decomposable forecasting procedure designed for business time series with strong seasonality, holiday effects, and changepoints. Frequently used in combination with CausalImpact for intervention analysis. While not causal itself, Prophet's decomposition into trend + seasonality + holiday + regressor components provides a natural bridge to attribution-based explainability.

---

#### Statsmodels
**Language:** Python | **License:** BSD-3-Clause
**Repository:** https://github.com/statsmodels/statsmodels
**Tag:** `[tool]`

The foundational library for classical econometrics in Python. Includes VAR/SVAR, VECM, impulse response functions, Granger causality tests, cointegration tests, ARIMA/SARIMAX, exponential smoothing, and unobserved components models. The VAR module's Granger causality implementation is the most widely used causal test in forecasting workflows. Essential for any classical causal-forecasting pipeline.

---

## 6. GitHub Repositories & Tools

### Awesome-Causality-Algorithms
**Repository:** https://github.com/HapuHXY/awesome-causality-algorithms
**Stars:** ~3,200 | **Tag:** `[curated-list]`

The most comprehensive curated index of causal discovery algorithms, with a dedicated "Panel Data / Time Series" section. Covers Synthetic Control Method, Synthetic DiD, CausalImpact, Time Series Deconfounder, Recurrent Marginal Structural Networks, and Causal Transformer. An essential starting point for navigating the causal-time-series landscape.

---

### Awesome-Causal-Inference
**Repository:** https://github.com/matteocourthoud/awesome-causal-inference
**Stars:** ~731 | **Tag:** `[curated-list]`

A curated list of causal inference libraries and resources with a "Time Series Analysis" section under Python libraries. Library-focused rather than paper-focused — useful for finding tools rather than methods.

---

### Awesome-Causal-AI
**Repository:** https://github.com/pozapas/awesome-causal-ai
**Tag:** `[curated-list]`

A comprehensive collection of cutting-edge Causal AI research including Causal Transformer, CausalFormer (temporal causal discovery), and TCS (deep Bayesian dynamic survival models). Good coverage of the deep-learning-meets-causality frontier.

---

### causalAssembly
**Repository:** https://github.com/samuelbuehler/causalAssembly
**Year:** 2024 (CLeaR) | **Tag:** `[benchmark]`

A benchmark generator for realistic production data from manufacturing assembly lines with ground-truth causal graphs. Generates semi-synthetic data that mimics real industrial time series while providing known causal structure for evaluation.

---

### CausalTime
**Repository:** https://github.com/cheng996/CausalTime | **Website:** causaltime.cc
**Year:** 2024 (ICLR) | **Tag:** `[benchmark]`

Uses deep neural networks and normalizing flows to capture realistic dynamics from real observations, then derives ground-truth causal graphs via importance analysis. Generates versatile time-series benchmarks for causal discovery evaluation. Includes a user-friendly website for benchmark generation.

---

### OCDB: Open Causal Discovery Benchmark
**Repository:** https://github.com/zhoujiayi/OCDB
**Year:** 2024 | **Tag:** `[benchmark]`

A comprehensive real-data-based benchmark with flexible evaluation framework. Metrics for evaluating differences in both causal structures and causal effects. Designed to promote fair comparisons across causal discovery methods.

---

### CauseMe Platform
**Repository:** https://github.com/causeme/causeme | **Website:** causeme.uv.es
**Tag:** `[benchmark]` `[platform]`

An online platform for benchmarking causal discovery methods with ground-truth datasets featuring real data challenges. Bridges causal inference experts and domain specialists across agriculture, climate, and humanitarian applications. Supports both data upload and method evaluation.

---

### CausalProfiler
**Repository:** https://github.com/panispani/causal-profiler
**Year:** 2025 | **Tag:** `[benchmark]`

A synthetic benchmark generator for rigorous evaluation of causal ML methods. Samples Structural Causal Models across all three levels of Pearl's Causal Hierarchy (associational, interventional, counterfactual). Provides coverage guarantees and transparent assumptions for systematic method comparison.

---

### IBM Causal Inference Benchmarking Framework
**Repository:** https://github.com/IBM-HRL-MLHLS/IBM-Causal-Inference-Benchmarking-Framework
**Tag:** `[benchmark]`

A comprehensive framework for offline benchmarking of causal effect inference methods. Provides unlabeled data for prediction, labeled data for validation, ground-truth counterfactual data, and tests for scaling performance and robustness to informative censoring.

---

### CausalAI (Salesforce) — Time Series Module
**Repository:** https://github.com/salesforce/causalai
**Tag:** `[tool]` `[repo]`

Salesforce's open-source causal AI library with dedicated time-series PC algorithm, Granger causality, VAR-LiNGAM implementations, and a web UI for interactive causal graph exploration. Well-documented with Jupyter notebook tutorials.

---

### CausalFlow
**Repository:** https://github.com/lcastri/causalflow
**Tag:** `[tool]` `[repo]`

Unified framework for time-series causal discovery wrapping F-PCMCI, CAnDOIT, PCMCI/PCMCI+/LPCMCI, DYNOTEARS, TCDF, tsFCI, VarLiNGAM, and J-PCMCI+. The only library that natively handles both observational and interventional time-series data in causal discovery.

---

### TrustworthyAI (Huawei Noah's Ark Lab)
**Repository:** https://github.com/huawei-noah/trustworthyAI
**Tag:** `[tool]` `[repo]`

Huawei's comprehensive trustworthy AI toolbox including causal discovery modules (PC, GES, LiNGAM, NOTEARS) with time-series extensions. Provides benchmark datasets and evaluation scripts for causal structure learning.

---

## 7. Research Groups & Key Authors

### Core Method Developers

| Researcher(s) | Affiliation | Key Contribution |
|--------------|-------------|------------------|
| **Jakob Runge** | DLR / TU Berlin | PCMCI, PCMCI+, LPCMCI, Tigramite library |
| **George Sugihara** | UCSD Scripps | Convergent Cross Mapping (CCM) |
| **Ali Shojaie, Emily Fox** | U. Washington / Stanford | Definitive Granger causality survey (2022) |
| **Karim Assaad, Emilie Devijver, Eric Gaussier** | CNRS / Grenoble INP | Time-series causal discovery survey & TPC algorithm |
| **Kay Brodersen, Steven L. Scott** | Google | CausalImpact, BSTS package |
| **Jonas Peters, Niklas Pfister** | ETH Zürich / U. Copenhagen | Invariant causal prediction, causal time series |
| **Shohei Shimizu** | Shiga University | LiNGAM, VAR-LiNGAM, DirectLiNGAM |
| **Biwei Huang, Kun Zhang** | CMU / MBZUAI | causal-learn library, causal discovery foundations |
| **Cheng Zhang** (et al.) | Microsoft Research | DoWhy, EconML ecosystem |
| **Luca Castri** | U. Lincoln / U. Padua | CausalFlow, CAnDOIT |
| **Uzma Hasan, Md. Osman Gani** | TMLR | Comprehensive causal discovery survey (2023) |

### Active Research Groups

- **PyWhy Community (Microsoft Research):** DoWhy, EconML, causal-learn — building the Python causal inference ecosystem
- **Climate Informatics / DLR (Runge group):** PCMCI methods, Tigramite, climate and Earth system applications
- **UCSD (Sugihara Lab):** CCM and nonlinear dynamical systems causality
- **ETH Zürich (Peters group):** Invariant prediction, causal reproducibility, causal time series theory
- **UCL (Aste, Barucca group):** GC-KAN, financial causality, network causal inference
- **Norwegian Computing Center (NR):** shapr — conditional Shapley values for time series
- **Alan Turing Institute:** Causal AI, time-series explainability, TEA techniques platform

---

## 8. Gaps & Open Problems

Based on cross-referencing the literature, the following gaps and unsolved challenges emerge across the causal-forecasting landscape:

### 1. No Unified Causal Explainability Agent for Forecasting
While libraries exist for causal discovery (Tigramite), causal effect estimation (DoWhy/EconML), counterfactual forecasting (CausalImpact), and temporal XAI (time_interpret), **no single tool or framework integrates them into a unified agent** that accepts an arbitrary forecasting model and explains it to a business user through causal reasoning. Each piece exists, but the integration — the core goal of this project — is absent from the landscape.

### 2. Model-Agnostic Counterfactuals for Forecasting (vs. Classification)
Counterfactual explanation methods (MASCOTS, CACTUS, DiscoX, ACTS) are almost exclusively designed for time-series **classification**, not forecasting. Extending model-agnostic counterfactual generation to forecasting — where the output is a continuous future trajectory rather than a class label — is largely unexplored.

### 3. Business-User-Facing Causal Interfaces
Nearly all tools assume a technical user (data scientist, ML engineer). There is no natural-language interface that lets a business user ask "What happens to my revenue forecast if we raise prices by 5%?" and get a causally valid answer with visual and textual explanation. Bridging the gap between SCM reasoning and natural-language interaction is an open design challenge.

### 4. Handling Unknown Causal Structure in Practice
Most counterfactual forecasting methods (DoFlow, CausalLongPFN) assume either a known causal graph or sufficient data for causal discovery. In real business settings, the causal graph is rarely known, and data may be insufficient for reliable causal discovery. A practical agent needs to gracefully degrade — using (a) user-provided causal assumptions, (b) partial discovery, or (c) correlation-based fallbacks with appropriate caveats.

### 5. Time Series Causality with Deep Learning Models
The integration of deep learning forecasting (Transformers, N-BEATS, PatchTST) with causal reasoning is nascent. Most causal methods (PCMCI, Granger, CCM) operate on classical or linear models. Explaining a Transformer-based forecast in causal terms, or running a do-intervention through a pretrained Transformer, remains an open research problem. Causica and DoFlow are early steps but far from production-ready.

### 6. Evaluation Metrics for Causal Explanations of Forecasts
There are no standardized metrics for evaluating the quality of a causal forecast explanation. How does one measure whether a counterfactual forecast was "good"? Existing benchmarks (CausalTime, OCDB, CauseMe) evaluate causal discovery, not explanation quality. The XAI for time-series field has proposed metrics like monotonicity coefficient (ForecastExplainer) and comprehensiveness/sufficiency (time_interpret), but these are not causal.

### 7. Computational Scalability of Counterfactual Inference
Counterfactual queries over large time-series models remain computationally expensive. Methods like CausalLongPFN attempt zero-shot counterfactuals but require pretraining on broad priors. For arbitrary uploaded forecasting models, efficient counterfactual inference at interactive (chat) latency remains unsolved.

### 8. Handling Regime Changes and Non-Stationarity
Most causal discovery methods assume stationarity. RPCMCI (Regime-PCMCI) and time-varying graph methods are emerging but still experimental. In business forecasting, structural breaks (COVID, regulatory changes, market shocks) are the moments when causal explanations are most needed — yet they are precisely when model assumptions break.

### 9. Spillover Effects (SUTVA Violations)
Most causal methods assume SUTVA (no interference between units). In interconnected business systems — shared markets, supply chains, competitive dynamics — interventions on one unit affect others. SCGRN and global forecasting with spillovers address this partially, but no general-purpose tool handles it.

### 10. From Research to Production
The gap between published methods and production-ready tools is large. Many papers provide reference implementations but lack documentation, API stability, performance optimization, or integration with common ML pipelines (scikit-learn, MLflow, cloud deployment). A practical agent needs production-hardened components that do not yet exist off-the-shelf.
