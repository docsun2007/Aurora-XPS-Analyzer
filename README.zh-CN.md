# Aurora XPS Analyzer

[English](README.en.md)

Aurora 是 Sun’s Workshop 的 XPS 分析工具。在同一工程中管理样品、能量参考、分峰、文献比较和研究输出。常用流程包括逐样品 C1s 参考点校正、编辑当前拟合、材料背景标签、临时作者值对照、组分解释与配色、图页编排和输出。拟合、数值确认和化学解释各有独立状态。默认目标 284.8 eV 可编辑，适用性由研究者判断。

**1.0.0 Beta 1 · Windows x64 · 私有审阅**。使用已经有权限的 GitHub 账户访问[发行页](https://github.com/docsun2007/Aurora-Releases/releases)。草稿的可见性取决于账户权限。桌面程序本身无需登录 GitHub。

1. 核对附件中的 SHA256SUMS.txt。安装器文件名为 Aurora-1.0.0-beta.1-windows-x64-setup.exe。GitHub 自动生成的仓库归档提供发行资料，安装请使用 setup.exe。
2. 运行已核对来源的安装器，选择简体中文。可选桌面快捷方式默认不勾选，在开始菜单启动。
3. 将合成示例复制到自己的可写目录，使用 **文件 → 打开工程**，打开示例 .xpsproj，练习工程请另存。

| 用途 | 附加依赖 |
| --- | --- |
| 启动、受支持的常规 BE 导入、工程和拟合 | 安装包自带所需运行组件 |
| 生成 .xlsx | 生成本身不依赖 Microsoft Excel，查看请用兼容阅读器 |
| 使用 .opju | 本机合法可用且 COM 注册正常的 Origin |
| 使用 Thermo VGD 官方 BE | 新的自动 BE 获取需要完整经核查的 Avantage/厂商组件、Excel COM 及交互桌面；已有同源有效回执可按既有来源核查复用 |

[快速上手](docs/quickstart.zh-CN.md) · [依赖与格式](docs/dependencies.zh-CN.md) · [限制](docs/known-issues.zh-CN.md) · [手册](docs/manuals/README.md) · [合成示例](examples/README.md) · [发行说明](release-notes/1.0.0-beta.1.zh-CN.md)

请在有权限的 [Issues](https://github.com/docsun2007/Aurora-Releases/issues) 提供版本、构建号、Windows 版本、语言、最短复现步骤和脱敏提示。优先使用合成复现，保护真实数据和个人参考库。

Aurora 原创应用保留其权利。文献事实保留作者与 DOI，比较时请核对材料与能量参照。[私有审阅和第三方许可](licenses/PRIVATE-REVIEW.md)
