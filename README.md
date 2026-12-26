<h1 align="center">Abhishek Srivastava</h1>

<p align="center">
  <b>Scientific ML · Uncertainty Quantification · CFD & Particle Transport</b><br>
  Project Associate, Mechanical Engineering, IIT Palakkad · Ph.D., IIT Delhi (2026)
</p>

<p align="center">
  <a href="https://abhiresearch24.github.io"><img src="https://img.shields.io/badge/Website-222222?style=flat&logo=githubpages&logoColor=white" alt="Website"></a>
  <a href="https://scholar.google.com/citations?user=GuwU95QAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
  <a href="https://orcid.org/0009-0002-2269-0105"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=flat&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://www.linkedin.com/in/abhishek-srivastava-phd-863513a9"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:abhiresearch24@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I work at the intersection of **scientific machine learning**, **uncertainty quantification**, and **physics-based simulation (CFD and Lagrangian particle tracing)** for thermal-fluid and particulate systems:

- **Bayesian inverse problems & UQ** —amortized posterior inference using physics-informed surrogates (PINN, DeepONet) trained without labelled solver data, with variational (VAE-based) and simulation-based (neural posterior estimation) encoders, benchmarked against MCMC to show when the uncertainty can be trusted
- **Identifiability & sensor placement** — optimal experimental design for inverse heat transfer in jet impingement cooling: Fisher-information-based sensor layouts with certified bounds, joint estimation of jet-face and side-edge HTCs, validated on CFD–CHT data.
- **Charged-particle transport and capture** — CFD + electrostatics + particle tracing for aerosol deposition, rebound and capture on charged collectors
- **Explainable ML & multiobjective optimisation** — interpretable surrogates (SHAP, PDP, ALE) and surrogate-assisted multi-objective optimisation (NSGA-II) for compact electrostatic particle collectors

### Publications

- **Analyzing the impact of charge particle rebound on spherical collector efficiency via explainable machine learning** — *Powder Technology* 469 (2025) 121803. [DOI](https://doi.org/10.1016/j.powtec.2025.121803)
- **Influence of nonuniform electric field due to a spherical collector on the particles' dynamics in quiescent air** — *Journal of Electrostatics* 129 (2024) 103916. [DOI](https://doi.org/10.1016/j.elstat.2024.103916)
- **Conditioning-dependent variational inference for uncertainty quantification in physics-based inverse problems** . [arXiv](https://arxiv.org/abs/2609.25145)

Full list: [Google Scholar](https://scholar.google.com/citations?user=GuwU95QAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0002-2269-0105)

### Code

| Repository | Description |
|---|---|
| [Explainable-AI-Framework](https://github.com/abhiresearch24/Explainable-AI-Framework) | Model comparison and SHAP / PDP / ICE explanations for tabular regression, built for interpreting simulation surrogates |
| [Clustering-and-Optimisation-Framework](https://github.com/abhiresearch24/Clustering-and-Optimisation-Framework) | Coupling Clustering with optimisation to identify meaningful regions and decide bound of optimisation |

### Tools

Python · TensorFlow · scikit-learn · LightGBM · SHAP · FEniCS · COMSOL Multiphysics
