# Dependencies and input formats

[简体中文](dependencies.zh-CN.md) · [Overview](../README.en.md)

| Data or task | Scope |
| --- | --- |
| Windows | Windows x64 target. See the manifest for tested combinations |
| CSV | Clear headers and numeric columns. Verify BE/eV, intensity, and region |
| VAMAS / NPL | Limited NORM/REGULAR data contract |
| XLS | Verified source layouts. Ordinary XLSX output is not a general input format |
| DAT / AVG | DAT follows specified author formats. AVG is limited to supported single-level structures. Check the axis |
| VGD | Automatic official BE is tied to Avantage 6.10.0.59, checked signature and digest, Excel COM and an interactive desktop. KE can remain a preview |
| .xpsproj | Use Open project. Import supported legacy single-spectrum JSON via Import legacy analysis and save separately |
| .xlsx and PNG | Aurora can generate them. Use a compatible reader |
| .opju | Local registered Origin COM is required. The minimum version check is Origin 2023. Historical testing mainly used 2026. See candidate validation in the manifest |
