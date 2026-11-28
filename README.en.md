<p align="center">
  <img src="assets/aurora-logo.png" width="160" alt="Aurora official A2 app icon: aurora, pine forest and lake reflections">
</p>

<h1 align="center">Aurora-XPS Analyzer</h1>
<p align="center"><strong>XPS peak fitting and scientific plotting</strong></p>
<p align="center">Sun’s Workshop · Windows x64 · 1.0.0 Beta 1</p>
<p align="center">Manage XPS samples, reference energy axes, fit peaks, compare literature and prepare figures in one project.</p>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

[Features](#features) · [Screenshots](#screenshots) · [Version and installation](#version-and-installation) · [Manuals and examples](#manuals-and-examples) · [Feedback](#feedback)

> **Private review candidate.** The release remains a draft prerelease, with installation checks still outstanding; see [known limitations](docs/known-issues.en.md). Access to this repository and its release assets requires the appropriate GitHub account permissions.

## Workbench and sample management

Organize measurements by sample and spectral region. View experimental data, component curves, residuals and the current operation state in one workbench.

All four screenshots show **actual Windows interfaces or outputs from the 1.0.0 Beta 1 installed candidate**, using synthetic teaching data. The workbench and Origin capture use Chinese UI; the editing and literature captures use English UI with some source descriptions retained in Chinese. These results and interpretations are demonstrations, not scientific conclusions about measured materials.

![Aurora Chinese workbench with A/B synthetic samples, multiple regions, a two-component C1s result, residuals and quality warnings](assets/workbench.png)

## Features

### 1. Samples and spectra

Keep samples and their C1s, O1s and other spectral regions in one project, with each measurement's source and identity preserved. Check the energy axis, intensity and sample mapping before analysis. See [dependencies and input formats](docs/dependencies.en.md) for supported formats and the conditions for the official VGD route.

### 2. Per-sample energy referencing

Locate a reference on trusted binding-energy data, preview the shift and explicitly apply it to selected, applicable regions of that sample. The original axis and correction history remain available. The target is editable: 284.8 eV is not universally appropriate. A kinetic-energy preview does not establish a trusted binding-energy axis.

### 3. Interactive fitting and residual checks

Generate a numerical draft and inspect its residuals and quality warnings. Drag peaks, edit parameters, set bounds and locks, and optimize again. Working drafts, numerical results and confirmation states remain separate; existing results can be edited further. Models have defined limits, and numerical convergence does not prove a chemical state.

### 4. Literature facts and material context

Inspect authors' reported peak positions, precision, materials and energy-reference conditions. Use applicable reports for factual comparison, or link primary and supporting references for permitted uses. Material context, candidate interpretations and user adoption remain distinct. Proximity to a reported peak position does not automatically establish a chemical assignment.

### 5. Figure pages and component colors

Preview a result directly, then create figure pages when needed to organize spectra, interpretation labels and component colors. A page draft, changes applied to the project and a project saved to disk have separate states, so figures can be checked and revised before output.

### 6. Output and project recovery

Export Excel tables, images and supported editable Origin projects. Save data, analysis and figure-page state in an `.xpsproj` file to continue later. Origin output requires a legally usable local Origin installation with working COM registration; generating Excel files does not require Microsoft Excel.

## Screenshots

### Peak editing and residuals

Review curves alongside their parameters. The drag handles adjust the working draft. Optimize again after editing, then assess the residuals and quality warnings before adopting a result.

![Aurora English peak editor with synthetic C1s components, orange drag handles, a parameter table and residuals](assets/peak-editor.png)

### Literature facts and component interpretation

An author-reported value of **285.0 ± 0.1 eV** is shown as a temporary factual comparison, together with the difference from the current center and material/reference limitations. Viewing the comparison does not adopt the reference or confirm a chemical assignment; the unassociated state remains visible.

![Aurora English literature interface showing an author-reported range, center difference, material limits and unassociated state](assets/literature.png)

### Scientific figures and actual output

This Aurora output was opened in **OriginPro 2026**, with figure pages and data windows present. The foreground shows a stacked O1s page. Figures remain editable in the relevant tool; check samples, result versions and display settings before export.

![Aurora synthetic output actually opened in OriginPro 2026, showing a stacked O1s page and project windows](assets/figure-page.png)

## From spectra to results

**Import and check samples → reference the energy axis if needed → generate and edit a fit draft → review residuals and references → confirm applicable results → arrange figures, save the project and export.**

You can preview results without creating a figure page first. Start with the synthetic examples; the quick start and illustrated manuals explain individual controls and state indicators.

## Version and installation

**Aurora 1.0.0 Beta 1 · Windows x64 · Private draft / prerelease**

- [Open this version's draft release](https://github.com/docsun2007/Aurora-XPS-Analyzer/releases/tag/untagged-7bfd810a3a450485b714)
- [Windows x64 installer: Aurora-1.0.0-beta.1-windows-x64-setup.exe](https://github.com/docsun2007/Aurora-XPS-Analyzer/releases/download/untagged-7bfd810a3a450485b714/Aurora-1.0.0-beta.1-windows-x64-setup.exe)
- [SHA-256 checksums](manifests/1.0.0-beta.1/SHA256SUMS.txt) · [Release notes](release-notes/1.0.0-beta.1.en.md)

Draft and asset visibility depends on account permissions; read-only repository access does not necessarily include draft access. Use an authorized account. The desktop application itself does not require a GitHub login. The installer is unsigned: verify its private source and checksum, and follow your organization's installation policy. GitHub's repository source archive contains product documentation; install using the `setup.exe` above.

Representative operations were tested on Windows 11 x64 in an isolated installation environment. Clean-machine installation, ordinary file associations and upgrades from older versions remain among the gaps. See [dependencies](docs/dependencies.en.md), [known limitations](docs/known-issues.en.md) and the [version manifest](manifests/1.0.0-beta.1/release-manifest.json) for conditions and actual verification scope.

## Manuals and examples

- **Complete PDF manuals:** [简体中文](docs/manuals/1.0.0-beta.1/Aurora-User-Manual-zh-CN-1.0.0-beta.1.pdf) · [English](docs/manuals/1.0.0-beta.1/Aurora-User-Manual-en-US-1.0.0-beta.1.pdf)
- **Quick start:** [简体中文](docs/quickstart.zh-CN.md) · [English](docs/quickstart.en.md)
- **Practice files:** [Synthetic inputs and reopenable example projects](examples/README.md)
- **More resources:** [PDF / DOCX manual index](docs/manuals/README.md) · [Private review and licensing](licenses/PRIVATE-REVIEW.md) · [Third-party notices](licenses/THIRD-PARTY-NOTICES.txt)

Copy examples to a writable folder before practicing, and keep the originals. Numerical confirmation in a teaching exercise is not scientific approval of a measured sample.

## Aurora and Sun’s Workshop

Aurora is Sun’s Workshop's XPS analysis and plotting application. The established brand brings together aurora light, conifer forests and lake reflections. The workbench keeps data, parameters, interpretations and output in a project that can be revisited and edited.

This repository is the product and user-documentation entry point. Development code remains in a separate [private source repository](https://github.com/docsun2007/Aurora-XPS-Analyzer-Source), available according to authorization. Current scientific scope, literature-use boundaries and historical limitations are unchanged by this page or the repository rename.

## Feedback

Use [GitHub Issues](https://github.com/docsun2007/Aurora-XPS-Analyzer/issues) for reproducible problems or suggestions. Include the version, Windows environment, steps, and expected versus actual behavior. Prefer a synthetic reproduction, and remove local paths, private experimental data and personal reference-library content before uploading.
