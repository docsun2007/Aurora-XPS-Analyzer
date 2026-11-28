# Aurora XPS Analyzer

[简体中文](README.zh-CN.md)

Aurora is an XPS analysis tool from Sun’s Workshop. It brings samples, energy referencing, fitting, literature comparison, and research outputs into one project. Common tasks include sample-specific C1s referencing, editing from the current fit, material tags, temporary comparisons with published values, component interpretation and color, figure pages, and export. Fitting, numerical confirmation, and chemical interpretation are separate states. Researchers can edit the default 284.8 eV reference and judge its suitability.

**1.0.0 Beta 1 · Windows x64 · Private review**. Visit the [releases page](https://github.com/docsun2007/Aurora-Releases/releases) with an account that already has access. Whether a draft is visible depends on your permissions. The desktop application runs without a GitHub login.

1. Check the SHA-256 against SHA256SUMS.txt in the attachments. The installer is Aurora-1.0.0-beta.1-windows-x64-setup.exe. GitHub’s automatic repository archives contain release materials. Install using the setup executable.
2. Run the verified installer and choose English. The desktop shortcut is optional and unchecked by default. Start Aurora from the Start menu.
3. Copy the synthetic examples to a writable folder. Select **File → Open project** and open the example .xpsproj. Save practice work as a separate project.

| Task | Additional dependency |
| --- | --- |
| Launch, supported ordinary BE imports, projects, and fitting | Necessary runtime components are included |
| Create .xlsx | Microsoft Excel is unnecessary for generation. Read it with a compatible viewer |
| Use .opju files | Lawfully usable local Origin installation with working COM registration |
| Use official BE from Thermo VGD | Fresh automatic BE acquisition requires the full verified Avantage/vendor-component, Excel COM and interactive-desktop chain. Matching previously verified receipts can be reused under the existing source checks |

[Quick start](docs/quickstart.en.md) · [Dependencies and formats](docs/dependencies.en.md) · [Limitations](docs/known-issues.en.md) · [Manuals](docs/manuals/README.md) · [Synthetic examples](examples/README.md) · [Release notes](release-notes/1.0.0-beta.1.en.md)

If you have access, use [Issues](https://github.com/docsun2007/Aurora-Releases/issues) with the version, build, Windows version, language, shortest steps, and a redacted message. A synthetic reproduction protects laboratory data and personal reference databases.

Rights to the original application are retained. Published facts retain author and DOI attribution. Review the material and energy reference before comparing. [Private review and third-party terms](licenses/PRIVATE-REVIEW.md)
