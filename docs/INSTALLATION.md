# GeoView 1.0.0 — Installation and System Requirements

## Package
- Application: GeoView Desktop GIS
- Version: 1.0.0
- Installer: `GeoView_Setup_1.0.0.exe`
- Approximate download size: 1.4 GB
- Platform: Windows 10/11, 64-bit

## System requirements
The following are initial recommendations only. They are not confirmed minimum requirements until tested on clean Windows systems.

| Component | Initial recommendation |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Processor | 64-bit Intel or AMD CPU |
| Memory | 8 GB starting point; 16 GB or more recommended for larger imagery and AI |
| Storage | Installer, installed application, temporary processing files, and datasets require additional free space |
| Graphics | Standard display adapter; compatible NVIDIA GPU optional if supported by the bundled PyTorch build |
| Internet | Needed to download the installer; offline operation after installation has not been independently verified |

Performance depends on image dimensions, model architecture, memory, and CPU/GPU availability.

## Download and install
1. Visit the repository's **Releases** page.
2. Open **GeoView Desktop GIS 1.0.0**.
3. Under **Assets**, download `GeoView_Setup_1.0.0.exe`.
4. Save it locally and allow the download to finish.
5. Run the installer. If Windows shows a security prompt, verify that the file came from the official release and check its checksum before proceeding.
6. Follow the setup wizard and choose an installation location if prompted.
7. Launch GeoView from the Start menu or desktop shortcut.

If the application was packaged with all runtime dependencies, Python and the GIS/AI Python packages should not need separate installation.

## First launch
Open a small, non-sensitive raster or vector sample. Check map display, layer handling, project open/save, and the tools relevant to your workflow. Test AI segmentation with a small sample and inspect outputs before processing important datasets.

## Troubleshooting
- **Installer will not start:** confirm the download completed, check disk space, and download again from the official release.
- **Windows security warning:** an unsigned application may show an unrecognized-publisher warning. Verify its source and checksum; do not run files from untrusted sources.
- **Application will not launch:** restart Windows, retry, and record the exact error message and Windows version.
- **Processing is slow or runs out of memory:** use smaller image tiles, close other memory-intensive applications, or use a computer with more RAM.
- **Incorrect map position:** check that the source data has valid CRS and georeferencing information.

## Uninstallation
Use **Settings → Apps → Installed apps**, select GeoView Desktop GIS, and choose **Uninstall**. Back up projects and datasets before manually removing folders.

## Support
When reporting a problem, include GeoView version, Windows version, steps to reproduce, error text, and data type/approximate size. Do not share private or restricted data.
