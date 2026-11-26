> [!NOTE]
> Edits to this wiki are proposals. They are reviewed before they become part of the iOPS resources.

iOPS is an umbrella initiative, not a project. These are its projects and shared research assets. Each is hosted and governed where its link points. Only attributes that the project model marks as public are shown, and only when they are known.

## Talk2PowerSystem

Talk2PowerSystem investigates how knowledge graphs and Large Language Models can allow engineers and applications to interact with CIM-based power-system information using natural language while maintaining traceability, explainability and alignment with industry standards.

The project provides an important technical foundation for several subsequent iOPS activities.

|            |                                                |
|------------|------------------------------------------------|
| Status     | closed                                         |
| Home       | <https://github.com/statnett/Talk2PowerSystem> |
| Repository | <https://github.com/statnett/Talk2PowerSystem> |
| Hosted by  | Statnett                                       |

Repositories:

- [`Talk2PowerSystem`](https://github.com/statnett/Talk2PowerSystem): project documentation, datasets, demonstrations and integration
- [`Talk2PowerSystem_LLM`](https://github.com/statnett/Talk2PowerSystem_LLM): Large Language Model and AI components
- [`Talk2PowerSystem_UI`](https://github.com/statnett/Talk2PowerSystem_UI): user-interface components

## Talk2PowerSystem Phase 2

Phase 2 continues the Talk2PowerSystem work. It is planned to be hosted within iOPS-RnD, either by moving the existing repositories or by starting new ones.

|           |                  |
|-----------|------------------|
| Status    | active           |
| Continues | Talk2PowerSystem |

## p-SWAMP

**Power Stability Wide Area Monitoring Protection (p-SWAMP)** provides an open and extensible R&D environment for future Wide Area Monitoring, Protection and Control innovation.

The project combines PMU-based monitoring, power-system analysis, advanced decision support and technologies developed through related iOPS activities.

p-SWAMP is maintained through its own project organisation while forming part of the wider iOPS R&D ecosystem. A fork within iOPS-RnD is under consideration.

|           |                                          |
|-----------|------------------------------------------|
| Status    | active                                   |
| Home      | <https://lfenergy.org/projects/p-swamp/> |
| Hosted by | LF Energy                                |
| Builds on | Talk2PowerSystem                         |

Repositories:

- `p-SWAMP` (planned): fork of p-SWAMP within iOPS-RnD, under consideration

## INNO4GRID

INNO4GRID investigates new approaches for power-system supervision and operation, including the use of PMU information, grid-state information and intelligent decision support.

INNO4GRID builds on technology and concepts developed through Talk2PowerSystem and related iOPS activities.

|           |                          |
|-----------|--------------------------|
| Status    | active                   |
| Home      | <https://inno4grid.eu/>  |
| Hosted by | the INNO4GRID consortium |
| Builds on | Talk2PowerSystem         |

## Shared research assets

### Nordic44

Nordic44 is a synthetic model of the Nordic high-voltage transmission system represented using the IEC Common Information Model (CIM).

It supports research, interoperability testing, simulation, model validation and demonstrations without exposing operationally sensitive grid information.

The synthetic-model work is evolving towards the next generation of shared Nordic research models within iOPS.

*Kind: model. Home: <https://github.com/statnett/Nordic44>*

### Nordic-SO

Shared synthetic power-system model, replacing Nordic44.

*Kind: model.*

### resources

The `resources` repository contains information and material intended to be reused across iOPS projects, including:

- common architecture and concepts;
- standards and interoperability guidance;
- reusable diagrams;
- documentation templates;
- examples and demonstrations;
- common data and metadata conventions;
- research and training material;
- iOPS branding and presentation material.

Project-specific information remains in the individual project repositories.

*Kind: resource. Status: active. Home: <https://github.com/iOPS-RnD/resources>*

### KGraphPy

Python tooling for standards-based knowledge graphs, with particular support for CIM/CGMES data handling, RDF, dataset packaging, metadata and DataOps/ModelOps workflows.

*Kind: software. Home: <https://github.com/statnett/KGraphPy>*

### KGVerifyPy

Python tooling for validation of standards-based knowledge graphs, including SHACL-based validation and validation workflows for CIM/CGMES and related semantic models.

*Kind: software. Home: <https://github.com/statnett/KGVerifyPy>*
