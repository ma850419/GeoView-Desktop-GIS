# GitHub Publication and Release Checklist

## 1. Create the repository
1. Create a **Public** GitHub repository, for example `GeoView-Desktop-GIS`.
2. Description: `GeoView Desktop GIS — Windows desktop GIS with AI-based image-segmentation workflows.`
3. Do not add an open-source license while licensing is undecided.
4. Upload this package's contents. Add only approved screenshots and logo files.
5. Do not upload source code, private datasets, credentials, API keys, or third-party model weights unless redistribution is authorized.

## 2. Validate the installer
1. Test the final installer on a clean Windows 10/11 64-bit computer.
2. Verify installation, launch, GIS workflows, AI inference, and uninstallation.
3. Scan the installer with reputable security software.
4. Calculate SHA-256 in PowerShell:
   ```powershell
   Get-FileHash .\GeoView_Setup_1.0.0.exe -Algorithm SHA256
   ```
5. Add the resulting hash to the release notes and release description.

## 3. Create the release
1. In the repository, select **Releases → Draft a new release**.
2. Create tag `v1.0.0`.
3. Title: `GeoView Desktop GIS 1.0.0`.
4. Paste `docs/RELEASE_NOTES_1.0.0.md` into the release description.
5. Attach `GeoView_Setup_1.0.0.exe` under release assets.
6. Confirm the filename and size, then publish.
7. Test the download link in a private/incognito browser window.

GitHub currently documents that each individual release asset must be **under 2 GiB**. A 1.4 GB installer should fit if its actual file size is below 2 GiB. GitHub states there is no total release-size or release-bandwidth limit. See https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases

## 4. Optional free project website
GitHub Pages is available for public repositories on GitHub Free.
1. Put `index.html` at the repository root.
2. Open **Settings → Pages**.
3. Under Build and deployment, select **Deploy from a branch**.
4. Choose `main` and `/ (root)`, then save.
5. Wait for deployment and open the site URL shown in Pages settings.

Keep the large installer as a GitHub Release asset, not in the website source repository.
Guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## 5. Public-release checklist
- [ ] Clean-machine installation test passed.
- [ ] App launch and key workflows tested.
- [ ] SHA-256 checksum published.
- [ ] Release asset downloads successfully.
- [ ] README and installation guide reviewed.
- [ ] Screenshots show the actual released application.
- [ ] Copyright and licensing terms reviewed.
- [ ] Support/issue-reporting route available.
- [ ] No private data or unauthorized third-party material included.

## 6. Licensing decision
Choose the distribution terms before release. Until then, do not add an OSI/open-source license or imply that redistribution/modification is permitted. Consider third-party dependency licenses and notices as part of the review.
