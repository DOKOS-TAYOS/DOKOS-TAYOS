<p align="center">
  <a href="./README.md"><strong>English</strong></a> | <a href="./README.es.md">Español</a>
</p>

<p align="center">
  <img src="./assets/profile-hero-en.svg" alt="Alejandro Mata Ali: tensor networks, quantum computing, scientific software and education" width="100%">
</p>

<p align="center">
  <strong>Quantum computing · Tensor networks · Scientific software · Applied AI</strong>
</p>

<p align="center">
  Quantum Computing Unit Coordinator at ITCL · Doctoral researcher at the University of Burgos · Spain
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mata-ali-alejandro/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Professional%20profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://scholar.google.com/citations?user=H2wPwc8AAAAJ"><img alt="Google Scholar" src="https://img.shields.io/badge/Google%20Scholar-Publications-4285F4?style=flat-square&logo=googlescholar&logoColor=white"></a>
  <a href="https://orcid.org/0009-0006-7289-8827"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-0009--0006--7289--8827-A6CE39?style=flat-square&logo=orcid&logoColor=white"></a>
  <a href="https://www.youtube.com/@whenphysics"><img alt="When Physics on YouTube" src="https://img.shields.io/badge/YouTube-When%20Physics-FF0000?style=flat-square&logo=youtube&logoColor=white"></a>
</p>

<p align="center">
  <a href="#software">Software</a> ·
  <a href="#windows-apps">Microsoft Store</a> ·
  <a href="#research">Research</a> ·
  <a href="#engineering">Applied AI & engineering</a> ·
  <a href="#teaching">Teaching</a> ·
  <a href="#projects">Selected projects</a>
</p>

## About

I am **Alejandro Mata Ali**, a researcher and scientific software developer working across **tensor networks, quantum and quantum-inspired algorithms, combinatorial optimization, and numerical methods**. I coordinate ITCL's Quantum Computing Unit and pursue doctoral research at the University of Burgos.

My work combines research and implementation: developing reproducible scientific tools, evaluating practical approaches, coordinating technical R&D, and communicating complex ideas. I also work on **applied AI**, particularly knowledge and instruction architectures, automation, and human-reviewable workflows. This is applied engineering and integration work, not fundamental research into foundation models.

<a id="software"></a>
## Maintained scientific software

Three open-source Python libraries are a central part of my work. They are published on PyPI and maintained as reusable tools rather than one-off research demos.

- **[Tensor-Network-Visualization](https://github.com/DOKOS-TAYOS/Tensor-Network-Visualization)**: 2D/3D visualization, inspection and debugging of tensor networks across scientific Python ecosystems.
- **[Tensor-Network-Editor](https://github.com/DOKOS-TAYOS/Tensor-Network-Editor)**: interactive visual authoring of tensor networks, with Python code generation for multiple backends.
- **[quantum-circuit-drawer](https://github.com/DOKOS-TAYOS/quantum-circuit-drawer)**: drawing, analysis, comparison and export of quantum-circuit representations and results.

**First steps:** [Visualization](https://github.com/DOKOS-TAYOS/Tensor-Network-Visualization#basic-usage) · [Editor](https://github.com/DOKOS-TAYOS/Tensor-Network-Editor#basic-use) · [Quantum circuits](https://github.com/DOKOS-TAYOS/quantum-circuit-drawer#quick-start).

**Related research:** [*Visual-to-Code Authoring, Tensor-Network Debugging, and Quantum-Circuit Inspection Tools in Python*](https://arxiv.org/abs/2606.08760) (2026, arXiv preprint), which presents this family of tools.

[Browse my published Python packages on PyPI](https://pypi.org/user/DOKOS-TAYOS/).

<a id="windows-apps"></a>
## Windows apps on Microsoft Store

I publish free scientific desktop apps for Windows. These two are available on Microsoft Store in Spain.

- **[RegressionLab](https://apps.microsoft.com/detail/9MWSB69HRS4R?gl=ES&hl=es-ES)** for fitting curves, estimating uncertainty, and plotting experimental data. [Source code](https://github.com/DOKOS-TAYOS/RegressionLab)
- **[DifferentialLab](https://apps.microsoft.com/detail/9NMFN3JQW7N9?gl=ES&hl=es-ES)** for numerically solving and visualizing differential and difference equations. [Source code](https://github.com/DOKOS-TAYOS/DifferentialLab)

I’m preparing Store editions of [Tensor Network Editor](https://github.com/DOKOS-TAYOS/Tensor-Network-Editor) and [TransTools](https://github.com/DOKOS-TAYOS/TransTools). The [Microsoft Store catalogue and support repository](https://github.com/DOKOS-TAYOS/Microsoft-Store) tracks availability and documents Windows packaging and installation checks.

<a id="research"></a>
## Research and publications

My research centres on tensor-network methods, quantum algorithms and simulation, discrete optimization (including QUBO, QUDO and Tensor QUDO), and efficient scientific computation. Selected recent work:

- **[Beyond Weight Reconstruction: Layer-Wise Compression Sensitivity in Large Language Models](https://arxiv.org/abs/2612.30995)**. Co-authored arXiv preprint, December 2026. Compressing individual layers had very different effects on model performance, and metrics weighted by activations or Fisher information better identified sensitive layers. We proposed a matrix product operator (MPO) compression method that uses activation statistics and requires no fine-tuning, along with a Fisher-inspired variant. In Qwen3 experiments, the activation-aware method reduced perplexity relative to weight-only MPO and prevented collapse in especially sensitive layers. Overall gains were modest, and some early attention layers remained sensitive.
- **[Simulating the finite-resolution HHL spectral filter with tensor networks and qudits](https://doi.org/10.1088/1402-4896/aea197)**. *Physica Scripta*, published September 2026. [Earlier arXiv version](https://arxiv.org/abs/2309.05290).
- **[Análisis comparativo de QAOA mediante la formulación Tensor QUDO para una variante del TSP aplicable a motores de búsqueda de viajes](https://revistas.unlp.edu.ar/JAIIO/article/view/22473)**. *JAIIO / ASQC 2026*, published October 2026. Related jointly developed [research software](https://github.com/DOKOS-TAYOS/Hotels-TSP-Tensor-QUDO).
- **[Visual-to-Code Authoring, Tensor-Network Debugging, and Quantum-Circuit Inspection Tools in Python](https://arxiv.org/abs/2606.08760)**. 2026, **preprint**, covering the three libraries above.

Other research implementations cover the travelling salesman problem, task scheduling, tensorized initialization, HHL, QAOA, and structured QUBO/QUDO formulations. **Preprints and peer-reviewed publications are distinguished explicitly** in the linked records.

For my broader publication record, see [Google Scholar](https://scholar.google.com/citations?user=H2wPwc8AAAAJ) or [ORCID](https://orcid.org/0009-0006-7289-8827).

<a id="engineering"></a>
## Applied AI and technical engineering

I design workflows that make it easier to find the right instructions, check results, and review decisions.

- **[Knotbase](https://github.com/DOKOS-TAYOS/knotbase)** is a library of indexed, reusable instructions for research, writing, software development, and GitHub workflows.
- **[Message Extraction Pipeline](https://github.com/DOKOS-TAYOS/message-extraction-pipeline)** is a pilot that turns incoming messages into structured order drafts using local pseudonymization, deterministic validation, and human approval.
- **[DocRefactor](https://github.com/DOKOS-TAYOS/docrefactor)** is a development preview for inventorying and planning the organization of existing document collections locally, with human review.

<a id="teaching"></a>
## Teaching and science communication

Teaching and public communication are ongoing parts of my work, alongside research and software development.

- **[When Physics](https://www.youtube.com/@whenphysics)**: courses, educational material and public explanations about physics, mathematics, quantum computing and related topics.
- **[Quantum algorithms with Qiskit](https://github.com/DOKOS-TAYOS/Curso_Algoritmos_Cuanticos_Qiskit)**: a completed, archived course with theory and practical notebooks.
- **[QAOA workshop](https://github.com/DOKOS-TAYOS/QAOA_Foro_Nuevos_Paradigmas)**: archived workshop materials on QUBO/Ising formulations and QAOA.
- **[Technical writing](https://medium.com/@alejandro-mata-ali)**: articles and explanations for audiences with different backgrounds.

<a id="projects"></a>
## Selected projects

This is a **curated selection**, not an exhaustive or automatically updated inventory. Some research implementations and completed applications are intentionally archived; an archived repository can still be useful as a reproducible reference.

<details>
<summary><strong>Tensor-network and quantum research implementations</strong></summary>

- [Travelling Salesman Problem with Tensor Networks](https://github.com/DOKOS-TAYOS/Traveling_Salesman_Problem_with_Tensor_Networks): TSP formulations, experiments and comparisons. [Preprint](https://arxiv.org/abs/2311.14344).
- [HHL with Tensor Networks](https://github.com/DOKOS-TAYOS/Tensor_Networks_HHL_algorithm): tensor-network simulation of an HHL spectral filter (archived).
- [Linear-chain QUBO, QUDO and Tensor QUDO](https://github.com/DOKOS-TAYOS/Lineal_chain_QUBO_QUDO_TensorQUDO_Solver_with_Tensor_Networks): structured optimization problems.
- [Efficient Initialization of Tensor Networks](https://github.com/DOKOS-TAYOS/Efficient_Initialization_Tensor_Networks): finite normalization and initialization methods.
- [Task Scheduler with Tensor Networks](https://github.com/DOKOS-TAYOS/Task_Scheduler_with_Tensor_Networks): constrained scheduling experiments.
- [HoLCUs QAOA](https://github.com/DOKOS-TAYOS/HoLCUs_QAOA): Hadamard/LCU-based QAOA research.
- [Hotels-TSP-Tensor-QUDO](https://github.com/DOKOS-TAYOS/Hotels-TSP-Tensor-QUDO): QUBO, Tensor QUDO and QAOA experiments; jointly developed with Adriano Lusso (archived).

</details>

<details>
<summary><strong>Teaching tools and earlier scientific software</strong></summary>

- [Mini-Qiskit with Tensor Networks](https://github.com/DOKOS-TAYOS/Mini-Qiskit_with_Tensor_Networks): educational quantum-circuit simulation with statevectors and tensor networks (archived).
- [Shor Algorithm](https://github.com/DOKOS-TAYOS/Shor-Algorithm): educational implementations, with third-party code attribution retained in the repository (archived).
- [FPUT experiment](https://github.com/DOKOS-TAYOS/Experimento-FPUT): numerical simulation in Fortran and Python (archived).
- [Skyrme-rho with an instanton approximation](https://github.com/DOKOS-TAYOS/Skyrme-rho-with-6-term-in-instanton-app): symbolic and numerical research connected to my master's thesis (archived).
- [desktop_config](https://github.com/DOKOS-TAYOS/desktop_config): a Streamlit application for desktop layout, daylight and glare assessment (archived).

</details>

<a id="stack"></a>
## Technical toolkit and links

**Research and software:** Python, NumPy, SciPy, PyTorch, Qiskit, CUDA-Q, tensor-network libraries, Matplotlib, Jupyter and Streamlit.

**Find more:** [Public GitHub repositories](https://github.com/DOKOS-TAYOS?tab=repositories) · [PyPI](https://pypi.org/user/DOKOS-TAYOS/) · [Google Scholar](https://scholar.google.com/citations?user=H2wPwc8AAAAJ) · [ORCID](https://orcid.org/0009-0006-7289-8827) · [LinkedIn](https://www.linkedin.com/in/mata-ali-alejandro/).

<p align="center"><em>Research, reusable software, technical coordination and scientific education.</em></p>