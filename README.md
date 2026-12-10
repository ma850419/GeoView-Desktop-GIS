# GeoView Desktop GIS
**Version 1.0.0 | Windows 10/11 (64-bit) | Binary distribution**

GeoView is a Windows desktop Geographic Information System for viewing geospatial data and working with AI-based image-segmentation workflows.

**Download:** [GeoView v1.0.0 Release](../../releases/tag/v1.0.0)  
**Installer:** `GeoView_Setup_1.0.0.exe` (approximately 1.4 GB)

## Capabilities
- Raster and vector geospatial data workflows, including GeoTIFF imagery and shapefiles.
- Project open/save, layer management, and symbology controls.
- Feature identification and attribute-table inspection.
- Supported AI image-segmentation workflows and visualization of relevant inputs and outputs.

Confirm all listed features against the exact tested 1.0.0 build before publishing.

## Install
1. Open the v1.0.0 release page.
2. Download `GeoView_Setup_1.0.0.exe` from **Assets**.
3. Optionally verify the SHA-256 checksum published with the release.
4. Run the installer and follow the setup wizard.
5. Launch GeoView from the Start menu or desktop shortcut.

See [Installation and System Requirements](docs/INSTALLATION.md).

## Initial system recommendations
- Windows 10 or Windows 11, 64-bit.
- 64-bit Intel or AMD processor.
- 8 GB RAM as a starting point; 16 GB or more recommended for larger imagery and AI workloads.
- Storage for the 1.4 GB installer, installed application, temporary files, and datasets.
- GPU optional; NVIDIA acceleration depends on the bundled PyTorch build and compatible drivers.

These are provisional recommendations, not verified minimum specifications. Test on clean target computers before release.

## Support
Report reproducible problems through the repository's Issues page. Include GeoView and Windows versions, steps to reproduce, and error messages. Do not upload confidential datasets.

## Distribution and licensing
This repository distributes the compiled Windows installer only; it does not publish source code. **License status: undecided.** No open-source license is granted at this time. Do not assume permission to modify or redistribute the application. The copyright holder should select and publish terms before public distribution.

## Disclaimer
Users are responsible for validating geospatial and AI-generated outputs for their intended use.
