# Build Distribution Tools (`/__Build/`)

This folder contains VIs and configuration files to build Property Saver distribution packages for installation on end-user computers.


## Preamble

1. A **standard** distribution package must comply with these requirements:
   * It is a `.vip` package.
   * It is built for (and contains all VIs saved in) **LabVIEW 2014**.

2. LabVIEW versions for the VIs:
   * All source Property Saver VIs in this repository are saved in **LabVIEW 2014**.

*(Note: To create a **standard** distribution using the VIPM Package Builder, you MUST have LabVIEW 2014 installed. If you do not have it installed, you can create a **non-standard** distribution (see below). **IMPORTANT:** Non-standard distribution packages CANNOT be distributed over the official channels, including but not limited to `VIPM`.)*


## Creating **standard** Property Saver distribution

1. Open the `/__Build/Property Saver.vipb` file in the **VIPM Package Builder** and build the package.


## Creating **non-standard** Property Saver Distribution

1. Create your `.vipb` file. You can use `/__Build/Property Saver.vipb` as a template and reconfigure it for your needs (e.g., changing the target LabVIEW version).

2. Follow the same build steps as described for creating a standard distribution, except that you will use your custom `.vipb` file.
