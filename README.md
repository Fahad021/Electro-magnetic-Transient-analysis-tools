# Electromagnetic-Transient-analysis-tools

Curated list of power-systems **electromagnetic transient (EMT)** simulation tools.

> Scope: software used for EMT studies in power systems (EMTP-type simulation, switching transients, converter-rich grids, protection/control interaction, and hardware-in-the-loop style EMT workflows).
>
> Note: this list is curated (not guaranteed exhaustive) and grouped for discoverability.

## Commercial / Proprietary EMT tools

- [**EMTP-RV / EMTPWorks**](https://www.emtp.com/) (EMTP)
- [**PSCAD / EMTDC**](https://www.pscad.com/) (Manitoba Hydro International)
- [**ATP / ATPDraw**](https://www.atpdraw.net/) (Alternative Transients Program ecosystem; ATP licensing restrictions apply)
- [**PowerFactory (RMS + EMT)**](https://www.digsilent.de/en/powerfactory.html) (DIgSILENT)
- [**PSS®E**](https://www.siemens.com/psse) with EMT add-ons / TS module integrations (Siemens PTI ecosystem)
- [**Simscape Electrical (Specialized Power Systems)**](https://www.mathworks.com/products/simscape-electrical.html) (MathWorks MATLAB/Simulink)
- [**PLECS Standalone / Blockset**](https://www.plexim.com/products/plecs) (Plexim; switching and converter-focused EMT)
- [**PSIM**](https://www.altair.com/psim/) (Altair)
- [**Hypersim**](https://www.opal-rt.com/software/hypersim/) (OPAL-RT; real-time EMT)
- [**RTDS / RSCAD**](https://www.rtds.com/) (RTDS Technologies; real-time EMT)

## Open-source / Source-available tools used for EMT-style studies

- [**OpenModelica**](https://openmodelica.org/) + Modelica power-system libraries (library-dependent EMT capability)
- [**GridLAB-D**](https://github.com/gridlab-d/gridlab-d) (distribution-focused dynamic simulation; some transient workflows)
- [**OpenDSS**](https://github.com/epri-dev/OpenDSS) / [**DSS C-API**](https://github.com/dss-extensions/dss_capi) / [**OpenDSSDirect**](https://github.com/dss-extensions/OpenDSSDirect.py) (quasi-static with transient-related workflows for distribution studies)
- [**DPsim**](https://github.com/sogno-platform/dpsim) (open-source dynamic power-system simulator with EMT-oriented capabilities)
- [**ANDES**](https://github.com/CURENT/andes) (open-source power-system dynamics; mainly phasor-domain but often used in adjacent studies)
- **GNU Octave + power-system transient scripts/toolboxes** (project-dependent)

## Real-time / HIL-focused EMT simulation platforms

- [**RTDS + RSCAD**](https://www.rtds.com/)
- [**OPAL-RT eMEGAsim / Hypersim**](https://www.opal-rt.com/)
- [**Typhoon HIL Control Center**](https://www.typhoon-hil.com/) (converter and microgrid EMT/HIL workflows)

## Widely used ecosystems with EMT-compatible modeling workflows

- **MATLAB/Simulink + Simscape Electrical**
- **Modelica ecosystems (OpenModelica, Dymola, etc.)**
- **Python-based custom EMT workflows** (NumPy/SciPy/JAX-based in-house solvers; project-specific)

## Selection notes

When selecting an EMT tool, typical decision criteria are:

- required model fidelity (switching-level vs averaged models),
- solver performance and stiffness handling,
- vendor model/library availability,
- real-time/HIL requirements,
- co-simulation support (protection, controls, communication),
- licensing, reproducibility, and automation APIs.
