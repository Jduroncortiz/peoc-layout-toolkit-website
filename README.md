# PEoC Extractor — Academic website

## Project links

- [Academic website](https://jduroncortiz.github.io/peoc-layout-toolkit-website/)
  — public documentation and scientific results.
- [Software source repository](https://github.com/Jduroncortiz/peoc-layout-toolkit)
  — private; access restricted to authorised collaborators.

An academic prototype developed in the context of KU Leuven’s Power Electronics on Chip course. The site explains distributed resistance extraction, current-density analysis and constrained Metal3 optimisation in KLayout, including scientific limitations and an exploratory measured-device comparison.

Open `website/index.html` locally. For GitHub Pages, configure the supplied workflow to deploy `website/`. The source repository and its historical development records remain private pending review; this repository contains documentation, not the software.

Nine pages: Home, Background, Manual, Examples, Design Discussion, Validation & Results, References, an academic demonstration linked only from Home, and a discussion worksheet. Equations are precompiled with real pdfLaTeX (Computer Modern) into SVG; original LaTeX strings are in `website/assets/equation-provenance.json`. No external runtime dependencies.

The software is a release candidate (`v0.5.0rc5`), not silicon-validated or a sign-off tool. AI-assisted software engineering and scientific review under student direction are disclosed. See References for attribution and provenance.

## Development roadmap (proposed, not released)

The next optimisation study investigates physics-guided deterministic search and optional CPU-local Gaussian-process/Bayesian candidate selection for static R_ON at matched conditions. A manual taper is retained as an admissible incumbent and all finalists are solved and independently verified. No LLM is required or included in this stage. An optional local language-model design assistant belongs only to a hypothetical long-term integrated workbench, after verification of the underlying tools. The GF180MCU and custom profile implementation is developer-reported; full regression and final assessor review are pending. The published baseline remains rc5.
