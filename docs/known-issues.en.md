# Known limitations

[简体中文](known-issues.zh-CN.md) · [Overview](../README.en.md)

- Numerical configurations have material and energy-axis boundaries. C/O/N symmetric components, limited full P/S/K doublets, and limited FeO/CoO/NiO envelopes cannot establish chemical identity on their own. Independent data are needed to extend the scientific validation.
- Energy referencing, optimization, numerical confirmation, and adopted interpretations have independent states. Quality messages, author references and their reported ranges retain their meaning. Leave a peak unassigned when a suitable candidate is unavailable.
- This candidate and its installer are unsigned. Verify the official release and SHA-256 and follow local security policy. Windows ARM64, Wine, other Windows versions, and unlisted vendor and COM combinations are outside the validated scope.
- Reopen the saved project in the current version. Save legacy files to a new copy and keep the original if compatibility fails. A page survives reopening after applying it and saving the project to disk.
- Keep your existing Origin project and export to a fresh folder. If an OPJU fails to reopen, record the version and error. Excel, PNG and project outputs can be used independently.

Release validation used Windows 11 Home 25H2 x64 (26200.9974) and a task-isolated installation directory with the frozen application payload. It was not a clean virtual machine or a separate Windows user. The test installer intentionally omitted normal Shell and uninstall registration to protect the existing desktop. Full clean-machine installation, ordinary Windows file associations, desktop/Start menu integration, and prior-version upgrades remain unverified. The final manifest distinguishes measured application behavior from these environment gaps.

The installed executable generated a three-page OPJU and a new owned OriginPro 2026 x64 10.30018 session independently reopened it. The historical intermittent Origin reopening issue remains a limitation, not a proven global fix. Installed VGD/official-BE acquisition was not executed: the previously designated local input was unavailable. Historical source-workspace acquisition evidence does not establish installed-build compatibility.

This version is a public Beta prerelease. User acceptance of the icon fix applies to the project file icon. The limitations above and the original scope of prior workflow acceptance continue to apply.
