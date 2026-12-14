# Welcome to the FiberQ Wiki

**Open-source engineering tools for fiber-optic telecommunications infrastructure.**

[![Website](https://img.shields.io/badge/Website-FiberQ-black?style=flat-square)](https://www.fiberq.net/)
[![QGIS](https://img.shields.io/badge/QGIS-Plugin_Repository-589632?style=flat-square&logo=qgis&logoColor=white)](https://plugins.qgis.org/plugins/fiberq/)
[![Release](https://img.shields.io/github/v/release/vukovicvl/fiberq?style=flat-square)](https://github.com/vukovicvl/fiberq/releases)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square)](https://github.com/vukovicvl/fiberq/blob/main/LICENSE)
[![NLnet](https://img.shields.io/badge/Funded_by-NLnet-black?style=flat-square)](https://nlnet.nl/project/FiberQ/)
[![Sponsor](https://img.shields.io/badge/Sponsor-FiberQ-EA4AAA?style=flat-square&logo=githubsponsors)](https://github.com/sponsors/vukovicvl)

---

## About FiberQ

FiberQ is a free and open-source QGIS plugin developed for the
planning, design, analysis, validation and documentation of
fiber-optic telecommunications networks.

The project aims to provide an open, interoperable and
vendor-independent engineering environment for telecommunications
operators, municipalities, contractors, GIS professionals and
network designers.

### Main capabilities

- FTTH, GPON and FTTx network design
- Underground and aerial infrastructure modelling
- Fiber-optic cable and duct management
- Telecommunications equipment and network elements
- Cable routing and slack management
- Automated topology and attribute validation
- Optical Schematic View
- Bill of Materials (BoM)
- Engineering reports and project documentation
- GeoPackage and PostGIS workflows
- CAD interoperability
- Open project interchange format

---

## Getting Started

### System requirements

| Component | Requirement |
|---|---|
| QGIS | 3.22 or later |
| QGIS 4 | Supported |
| Qt | Qt5 and Qt6 |
| Operating system | Windows, Linux or macOS |
| Licence | GPL-3.0-or-later |
| Current release | v1.7.0 |

### Installation

1. Open QGIS.
2. Navigate to **Plugins > Manage and Install Plugins**.
3. Search for **FiberQ**.
4. Click **Install Plugin**.
5. Open FiberQ from the QGIS toolbar.
6. Follow the Quickstart Guide to create your first network design.

Alternative installation packages are available from GitHub Releases.

- [QGIS Plugin Repository](https://plugins.qgis.org/plugins/fiberq/)
- [GitHub Releases](https://github.com/vukovicvl/fiberq/releases)
- [Official plugin website](https://www.fiberq.net/fiberq-qgis-plugin/)

---

## Documentation

All official documentation is freely available without
registration or subscription.

| Resource | Description |
|---|---|
| [User Guide](https://github.com/vukovicvl/fiberq/blob/main/docs/user-guide.md) | Complete plugin documentation |
| [Quickstart Guide](https://github.com/vukovicvl/fiberq/blob/main/docs/quickstart.md) | Create your first FTTH design |
| [Tutorial](https://github.com/vukovicvl/fiberq/blob/main/docs/tutorial.md) | Practical engineering workflow |
| [Demo Dataset](https://github.com/vukovicvl/fiberq/tree/main/docs/tutorial-data) | Example FTTH network project |
| [Official Documentation](https://www.fiberq.net/documentation/) | PDF guides, workflows and release documentation |
| [Video Resources](https://www.youtube.com/@fiberq) | Demonstrations and video tutorials |

Version-specific documentation is available for FiberQ
v1.3.0 through v1.7.0.

---

## Demo Dataset

A public demo dataset is available for learning and testing
FiberQ without creating a network from scratch.

The dataset contains:

- 74 network features
- All 24 FiberQ layer types
- A complete example FTTH neighbourhood
- Backbone, distribution and drop cables
- Underground and aerial infrastructure
- Network equipment and slack loops
- A QGIS project and GeoPackage database
- An intentionally introduced network fault for validation

The accompanying tutorial consists of 13 steps and takes
approximately 20 minutes to complete.

[Download the demo dataset and tutorial](https://www.fiberq.net/documentation/)

---

## Release History

| Version | Main development milestone |
|---|---|
| v1.0.0 | Initial public release |
| v1.3.0 | Database schema migrations |
| v1.4.0 | Automated network validation and reporting |
| v1.5.0 | Open project interchange format |
| v1.6.0 | Performance, spatial indexing and reliability |
| v1.7.0 | Automated testing and reproducible CI pipeline |
| December 2026 | User guides, quickstart and demo dataset |
| v1.8.0 | Planned for January 2027 |

[View all releases](https://github.com/vukovicvl/fiberq/releases)

---

## Testing and Quality Assurance

FiberQ uses automated testing, manual QGIS desktop testing
and reproducible build processes.

### Tested QGIS versions

- QGIS 3.22
- QGIS 3.40
- QGIS 3.44
- QGIS 4.0
- QGIS 4.2

### v1.7.0 testing results

| Metric | Result |
|---|---|
| Automated tests per QGIS version | 2,554 |
| Tested QGIS versions | 5 |
| Core logic statement coverage | 76.9% |
| Real QGIS desktop testing | 3.40 and 4.2 |
| Build environments | Docker / Podman |
| CI platforms | GitHub Actions / GitLab CI |

The testing and build pipeline can also run independently
of GitHub and GitLab.

### Technical documentation

- [Testing Guide](https://github.com/vukovicvl/fiberq/blob/v1.7.0/docs/testing.md)
- [CI Pipeline](https://github.com/vukovicvl/fiberq/blob/v1.7.0/ci/README.md)
- [Source Code](https://github.com/vukovicvl/fiberq)
- [GitLab Repository](https://gitlab.com/vukovicvl/fiberq)

---

## Open Interoperability

FiberQ promotes open data formats and infrastructure data
ownership, reducing dependency on proprietary engineering
software.

Supported workflows and formats include:

| Format | Purpose |
|---|---|
| GeoPackage | Local spatial database |
| PostGIS | Spatial database workflows |
| GeoJSON | Open spatial data exchange |
| KML / KMZ | Geographic visualization |
| DXF | CAD interoperability |
| FiberQ Interchange Bundle | Network project exchange with relationships |

The open interchange format is designed to preserve
network relationships when transferring projects between
compatible tools.

---

## FiberQ Ecosystem

FiberQ is part of a wider engineering software ecosystem.

| Product | Description |
|---|---|
| [FiberQ for QGIS](https://www.fiberq.net/fiberq-qgis-plugin/) | GIS-based fiber-optic network design |
| [FiberQ Schematics](https://www.fiberq.net/fiberq-schematics/) | Standalone optical schematic design in QGIS |
| [FiberQ CAD](https://www.fiberq.net/) | CAD tools for telecommunications engineering |
| [FiberQ Designer](https://fiberq.app/) | Browser-based network design environment, in development |

The tools are developed to support complementary
telecommunications engineering workflows.

---

## NLnet Foundation and NGI0 Commons Fund

FiberQ development has received support from the NLnet
Foundation through the NGI0 Commons Fund.

**Grant agreement: No. 101135429**

| Work package | Status |
|---|---|
| WP1 - Schema migrations | Delivered |
| WP2 - Network validation | Delivered |
| WP3 - Open interchange format | Delivered |
| WP4 - Performance and reliability | Delivered |
| WP5 - Automated tests and CI | Delivered |
| WP6 - Documentation and demo dataset | Published |
| WP6 - Tutorial videos | Planned |

- [Official NLnet Project Page](https://nlnet.nl/project/FiberQ/)
- [Funding, Deliverables and Reports](https://www.fiberq.net/nlnetfiberq/)

---

## Development Roadmap

### FiberQ v1.8.0 - January 2027 (planned)

- Integrated Splicing module
- Improved Optical Schematic View
- Multilingual toolbar support
- Support for 12 languages
- Improved schematic generation and labelling
- Workflow and usability improvements
- Performance optimizations
- Bug fixes

### Future development

- Extended multilingual user interface
- Advanced optical network analysis
- Improved GIS and CAD interoperability
- Extended telecommunications infrastructure modelling

The roadmap is subject to change based on development
progress, testing and community feedback.

---

## Community and Support

FiberQ welcomes feedback from telecommunications engineers,
GIS professionals, developers and open-source contributors.

- [Report a Bug](https://github.com/vukovicvl/fiberq/issues)
- [Feature Requests and Discussions](https://github.com/vukovicvl/fiberq/discussions)
- [Contributing Guidelines](https://github.com/vukovicvl/fiberq/blob/main/CONTRIBUTING.md)
- [GitHub Sponsors](https://github.com/sponsors/vukovicvl)
- [LinkedIn](https://www.linkedin.com/company/fiberq/)
- [YouTube](https://www.youtube.com/@fiberq)

When reporting an issue, please include:

- FiberQ version
- QGIS version
- Operating system
- Steps to reproduce
- Expected and actual behaviour
- Relevant QGIS logs or screenshots

---

## Research and Development

FiberQ also serves as a platform for research into
telecommunications infrastructure modelling, network
topology, open data models, automated engineering
workflows and GIS/CAD interoperability.

[Research and Publications](https://www.fiberq.net/research/)

---

## Author and Maintainer

**Vladimir Vukovic**

Telecommunications Engineer | Open-Source Developer |
IEEE Member | Creator of FiberQ

- [Professional Portfolio](https://www.fiberq.net/portfolio/)
- [LinkedIn](https://www.linkedin.com/in/vukovicvl/)
- [GitHub](https://github.com/vukovicvl/)
- [Official Website](https://www.fiberq.net/)

---

## Licence

FiberQ is distributed under the GPL-3.0-or-later licence.

Documentation and demo datasets may be distributed under
additional open licences, as specified in the corresponding
resources.

---

**FiberQ — Open tools. Open data. Open infrastructure.**