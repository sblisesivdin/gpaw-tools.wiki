# Welcome to gpaw-tools wiki!

`gpaw-tools` is a powerful and user-friendly tool designed to facilitate Density Functional Theory (DFT) and molecular dynamics (MD) simulations. It offers both a command-line interface and a graphical user interface (GUI), aiming to make DFT/MD calculations more accessible to individuals and small research groups. By integrating well-established libraries—ASE, ASAP3, KIM-API, Phonopy, and GPAW—as computational backends, `gpaw-tools` enables users to simulate material properties, optimize structures, investigate chemical reactions, and perform calculations on systems with many atoms. Researchers and students in fields like materials science, chemistry, and physics can explore electronic, elastic, optical, and phonon properties of materials without extensive programming expertise. The tool also produces visual outputs, such as potential energy surfaces, electronic band structures, and density of states plots.

Key features of `gpaw-tools` include:

- **Main Solver Script (`gpawsolve.py`):** Capable of running GPAW in Plane Wave (PW) or Linear Combination of Atomic Orbitals (LCAO) mode. It performs structure optimization (with ASE), equation of state and elastic tensor calculations (with elastic package), supports various exchange-correlation functionals (including hybrid functionals) for spin-polarized density of states and band structure calculations, electron densities, phonon calculations (with phonopy), and optical properties (RPA and BSE). Additionally, it can generate plots for density of states and band structures, and save all data and figures in an organized manner.

- **Force-Field Quick Optimization Script (`asapsolve.py`):** Utilizes ASAP3 and OpenKIM potentials for molecular dynamics calculations, providing a rapid pre-relaxation method.

- **Optimization Scripts:** Includes `optimize_cutoff.py`, `optimize_kpoints.py`, `optimize_kptsdensity.py`, and `optimize_latticeparam.py` to assist in selecting optimal cut-off energy, lattice parameters, and k-points.

- **Graphical User Interface (`gg.py`):** A simple GUI for `gpawsolve.py`, lowering the barrier for new users by allowing basic DFT calculations to be set up and run without manual scripting.

`gpaw-tools` is an open-source project (MIT licensed) under active development, continually improved with new features and enhancements. Feedback from the community is welcomed. Whether you prefer using the command-line or a GUI, `gpaw-tools` offers a convenient higher-level interface to powerful simulation engines, streamlining computational workflows for material science research.

## Wiki Contents

***

**THIS WIKI IS UNDER CONSTRUCTION. WE ARE MOVING THE MOST OF WEBSITE TO THE WIKI. FOR NOW, PLEASE CHOOSE TO USE [WEBSITE](https://sblisesivdin.github.io/gpaw-tools) FOR MORE RECENT INFORMATION.**

***

This wiki provides comprehensive documentation to help you get the most out of `gpaw-tools`. Explore the following sections to learn more:

- **[[About]]:** Detailed information about the purpose, features, and target audience of `gpaw-tools`.

- **Installation:** Step-by-step instructions and requirements for installing `gpaw-tools` on your system.

- **User Guide:** Guides on using both the command-line interface and the graphical user interface, including tutorials and examples.

- **Development:** Resources and guidelines for developers interested in contributing to the project, including code structure explanations.

- **FAQ:** Answers to frequently asked questions to assist users in troubleshooting common issues.

- **Release Notes:** A chronological list of changes and updates made in each version of `gpaw-tools`.

- **Resources:** Additional documents, articles, and related links to further support your use of `gpaw-tools`.

We encourage you to navigate through these sections to fully utilize the capabilities of `gpaw-tools` in your research and projects.
