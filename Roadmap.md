## Overview

BPED (_Brighter Pedestrian Evacuation Dynamics_ or _Building Pedestrian Evacuation Dynamics_) will be an open-source Python tool designed to simplify the use of the JuPedSim pedestrian simulation library for fire safety engineers, fire officers, students, and researchers.

The BPED name plays with the "biped" word, and is read as `/ˈbaɪpɛd/`.

BPED provides is a tool for:

- Setting up and running building evacuation simulations during fire scenarios (2.5D).
- Managing geometric and occupant input data.
- Performing Monte Carlo analyses for uncertainty quantification.
- Exporting both data and visualization results compatible with [ParaView](https://www.paraview.org/) and [Blender](https://www.blender.org/).

BPED uses the [JuPedSim](https://www.jupedsim.org/) pedestrian dynamics solver.

In a modular fashion, BPED will be integrated in web-based or local graphical user interfaces:

```mermaid
flowchart LR
    BFDS[BFDS GUI]
    json[json text]
    web[Web UI]
    BPED[BPED]
    JuPedSim[JuPedSim Solver]
    FDSVismap[FDSVismap]
    FDS[FDS Smoke data]
    Blender[Blender Vis]
    ParaView[ParaView Vis]
    LO[LibreOffice CSV]

    style BPED fill:#f9f,stroke:#333
    style JuPedSim fill:#47ff47,stroke:#333
    style FDS fill:#47ff47,stroke:#333

    web --> json;
    BFDS --> json;
    json --> BPED;

    BPED <==> JuPedSim

    BPED-->ParaView
    BPED-->Blender
    BPED-->LO

    FDS ==> FDSVismap ==> BPED

```

## Objectives

BPED aims to:

1. Provide a standardized input–output workflow for building evacuation simulations.
1. Enable expert users to perform complex pedestrian simulations with minimal setup.
1. Integrate with fire simulation results (e.g. NIST FDS) to include visibility and smoke toxicity effects on occupant performance.
1. Support Monte Carlo analyses for probabilistic evacuation assessment.
1. Facilitate validation and verification against established benchmarks.

## Core features

### Input handling

BPED uses a standardized JSON input file to define each simulation case.
The input file contains:

- Geometry
 - ~~Path to a DXF file describing building floors.~~
 - ~~Floor polygons representing navigable areas.~~
 - ~~Obstacles as exclusion polygons.~~
 - ~~Occupant positions (starting areas or rooms).~~
 - Egress waypoints (doors, stairs, corridors, ramps, sloped surfaces).
 - Places of safety (safe zones or assembly areas).
- Occupants
 - ~~Number of occupants for each starting position.~~
 - Physical and behavioral characteristics:
  - Size and body shape parameters.
  - Walking speed as a function of local density.
  - Walking speed as a function of visibility.
  - Pre-movement time distributions.
- Simulation
  - ~~Number of Monte Carlo repetitions.~~
  - Definition of egress decision algorithms (behavioral models).
  - Reference to NIST FDS case results for importing:
   - Visibility fields.
   - Smoke toxicity (FED, gas concentrations, temperature).
- Geometry Metadata
  - Either standardized DXF layer names, or
  - ~~Explicit mapping of DXF layers within the JSON input file.~~

### Simulation Core

- ~~Interfaces with JuPedSim for agent-based simulation.~~
- ~~Manages multiple runs with randomized parameters for Monte Carlo analysis.~~
- Reads and interpolates FDS field data at corresponding spatial locations.

- Outputs:
 - CSV data (trajectories, ~~evacuation times~~, visibility per occupant).
 - ParaView-compatible visualization files (e.g. .vtp, .vtu) and Blender formats.

### Output and Visualization

Post-processing utilities for:
- Trajectory visualization in ParaView.
- Optional export to Blender for animation (integration with BFDS).
- Aggregated Monte Carlo statistics.

## Future integrations and extensions

- Planned extension for IFC import (using ifcopenshell or IfcOpenShell-python).
- Definition of occupant libraries (profiles, demographics, impairments).
- Predefined groups (e.g. adults, elderly, children, persons with reduced mobility).
- Export of simulation data for visualization in Blender.
- Integration with the BFDS user interface to provide a unified workflow for:
 - Fire and evacuation modeling.
 - Data synchronization between FDS and BPED.

## Validation and Verification

BPED will include a Validation and Verification (V&V) suite, based on:
- IMO egress validation cases (e.g., MSC/Circ.1238).
- ISO 20414 benchmark cases.
- RiMEA guidelines and test cases: [RiMEA 4.1.1-d-e-1 (2025)](https://rimeaweb.wordpress.com/wp-content/uploads/2025/09/rimea-4.1.1-d-e-1.pdf)
- NIST technical report: Process for Verification and Validation of Building Fire Evacuation Models
([NIST publication link](https://www.nist.gov/publications/process-verification-and-validation-building-fire-evacuation-models)
)
- FDS-Evac Verification and Validatio scenarios [[FDS-Evac-Guide](https://github.com/tkorhon1/FDS-Evac-Guide/tree/master/InputFiles)

Each test will verify:
- Correct geometric interpretation.
- Agent movement consistency.
- Reproducibility across Monte Carlo runs.
- Agreement with reference results.

## Development timeline

Phase | Description | Milestones
-- | -- | --
1 | Prototype and Input Handling | Define JSON schema for BPED input. Generate JuPedSim scenario from JSON.
2 | Simulation Core Integration | Connect BPED to JuPedSim API. Implement Monte Carlo run management. Basic CSV output.
3 | Validation and Documentation | Develop V&V suite. Publish technical documentation and tutorial cases.
4 | FDS Coupling | Read FDS visibility/toxicity data (using [fdsvismap](https://github.com/FireDynamics/fdsvismap)).
5 | Visualization and Export | Generate ParaView-compatible files. Add Blender export option.
6 | Extended Features | Add occupant libraries and behavioral models.
7 | BFDS Integration | Link BPED interface and configuration management with the BFDS user interface.

## License

BPED will be released under an open-source license (e.g. MIT or GPLv3).
Community contributions are encouraged for Validation cases.
