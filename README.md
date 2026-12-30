# Property Saver toolkit for LabVIEW

Copyright (c) 2003-2026 Konstantin Shifershteyn. Licensed under the MIT License.

## Introduction
Property Saver helps to capture, save, reload, and copy the values and UI properties of Front Panel controls and indicators at runtime. It enables LabVIEW applications to store user interface layouts, test setups, and operator preferences and restore them across sessions.

The first release of Property Saver was developed for LabVIEW 6.0 and introduced to the community as freeware back in 2003. The last published unlicensed release was version 1.5.0 for LabVIEW 8.5 (2007). Although no new updates were released after that version, the toolkit remained widely used. The goal of this GitHub repository is to establish a clear open-source license (MIT), provide a standardized VIPM distribution method, and potentially encourage further community development.

## Tools and Requirements
To open, modify, or rebuild the various components of this toolkit, the following environment tools are used:
* **LabVIEW Version:** All LabVIEW VIs in this repository are saved natively in **LabVIEW 2014** format.

## No Dependencies & EU CRA Compliance
To simplify compliance tracking and risk assessments for commercial systems covered by the **EU Cyber Resilience Act (CRA)**, the dependency footprint and system interactions of this toolkit are detailed below:
* **Zero Third-Party Dependencies:** The toolkit is written in 100% pure LabVIEW graphical code. It does not utilize, bundle, or rely on any third-party open-source libraries, external packages, or commercial software components.
* **Native LabVIEW Execution:** All core logic consists exclusively of native LabVIEW primitives and standard functions.
* **Audit-Ready:** Because the full LabVIEW source code is completely unlocked and visible, the toolkit is 100% auditable for corporate Software Bill of Materials (SBOM) generation, supply-chain validation, and static code analysis.


## Maintenance & Support Notice
Property Saver is provided **AS IS, WITHOUT WARRANTY OF ANY KIND**. The author is an individual developer and **cannot guarantee technical support, email troubleshooting, or ongoing maintenance**. Because the full source code is unlocked, you have complete control. If you encounter a bug or wish to optimize the toolkit further for your specific needs, you are welcome to fork this repository, make modifications, and submit a Pull Request.

## Licensing (MIT)
This project is completely open-source under the terms of the **MIT License** (see the full text in the accompanying `LICENSE` file). 

You are entirely free to download, install, modify, and build Property Saver into your proprietary, closed-source commercial or distributed applications without any legal restrictions. The only requirement is that the original copyright notice and permission notice remain intact within the source code and distributions.

---

## Repository Structure

### Source files targeted to their respective LabVIEW directory locations
* `/user.lib/` folder contains Property Saver VIs and palettes targeted to `<labview>\user.lib\`.

### Building and Distribution
* `/__Build/` folder contains VIs and configuration files to build Property Saver distribution packages for installation on end-user computers.
* `/__Packaged/` folder is the target for distribution packages you build. See the [/__Packaged/README.md](/__Packaged/README.md) file for details.
