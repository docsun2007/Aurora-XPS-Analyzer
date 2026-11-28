<p align="center">
  <img src="assets/aurora-logo.png" width="160" alt="Aurora 正式 A2 主图标：极光、松林与湖面倒影">
</p>

<h1 align="center">Aurora-XPS Analyzer</h1>
<p align="center"><strong>XPS 谱图分峰及画图</strong></p>
<p align="center">Sun’s Workshop · Windows x64 · 1.0.0 Beta 1</p>
<p align="center">在一个工程中完成 XPS 样品管理、能量校正、分峰、文献对照与图表输出。</p>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

[功能概览](#核心功能) · [界面展示](#界面展示) · [版本与安装](#版本与安装) · [手册与示例](#手册与示例) · [反馈](#反馈)

> **当前为私有审阅候选版。** 发行保持草稿和预发行状态，安装验证仍有未覆盖事项；详见[已知限制](docs/known-issues.zh-CN.md)。本页及发行附件需使用具有相应权限的 GitHub 账户访问。

## 工作台与样品管理

按样品和谱区组织数据，在同一工作台查看实验谱、拟合曲线、残差及当前操作状态。

以下四张图均为 **1.0.0 Beta 1 安装候选的真实 Windows 界面或实际输出**，使用教学合成数据；画面中的结果及解释不代表真实材料的科学结论。部分操作截图为英文界面，作者材料说明保留原文。

![Aurora 中文工作台：A/B 合成样品、多谱区、C1s 双峰结果、残差与质量提示](assets/workbench.png)

## 核心功能

### 1. 样品与谱图管理

把不同样品及其 C1s、O1s 等谱区放入同一个工程，保留各条测量的来源与身份。导入后先核对能轴、强度和样品归属，再继续分析。受支持格式及 VGD 官方通路的环境条件见[依赖与输入格式](docs/dependencies.zh-CN.md)。

### 2. 逐样品能量校正

在可信结合能数据上定位参考、预览偏移，再明确应用到当前样品中选定的适用谱区；原始能轴和校正历史保留。目标参考值可修改，284.8 eV 并非适用于所有材料的默认结论。动能预览不能代替可信结合能。

### 3. 交互式分峰与残差检查

生成数值草稿，查看质量提示和残差，再拖动峰、编辑参数、设置边界与锁定并重新优化。当前草稿、数值结果及确认状态分别保留，既有结果可继续编辑。模型有明确的适用范围，数值收敛不等于化学态已经得到证明。

### 4. 文献事实与材料背景

查看作者报告的峰位、精度、材料与能量参考条件，将适用报道作为事实对照，或在允许的用途下关联主辅参考。材料背景、候选解释和用户采用分开记录；文献数值不会仅因接近实验峰就自动成为化学归属。

### 5. 图页编排与组分配色

直接预览结果，再按需要建立图页，组织谱图、解释名称与组分颜色。图页草稿、应用到工程和保存到磁盘各有明确状态，便于检查图形后继续修改。

### 6. 输出与工程恢复

输出 Excel 数据表、图像及受支持的可编辑 Origin 工程；用 `.xpsproj` 保存数据、分析和图页状态，便于关闭后继续工作。Origin 输出需要本机合法可用且 COM 配置正常的 Origin；生成 Excel 文件本身不要求安装 Microsoft Excel。

## 界面展示

### 分峰编辑与残差

把曲线与参数放在一起检查。图中的拖动柄用于调整当前草稿；修改后重新优化，再结合残差和质量提示判断是否采用结果。

![Aurora 英文峰编辑界面：合成 C1s 双峰、橙色拖动柄、参数表与残差](assets/peak-editor.png)

### 文献事实对照与组分解释

图中将作者报道的 **285.0 ± 0.1 eV** 画为临时事实对照，显示与当前中心的偏差及材料、能量参考限制。查看对照不等于采用该文献，更不等于确认化学归属；图中仍保留未关联状态。

![Aurora 英文文献界面：作者报道范围、中心偏差、材料限制与未关联状态](assets/literature.png)

### 科研图页与实际输出

图中为 Aurora 输出后由 **OriginPro 2026** 实际打开的工程，包含图页和数据窗口；前景为 O1s 堆叠图页。图形可继续在相应工具中编辑，输出前仍需核对样品、结果版本和显示设置。

![OriginPro 2026 中实际打开的 Aurora 合成输出工程，显示 O1s 堆叠图页与工程窗口](assets/figure-page.png)

## 从谱图到结果

**导入并核对样品 → 按需校正 → 生成与编辑分峰草稿 → 查看残差及参考依据 → 确认适用结果 → 编排图页、保存工程与导出。**

不必先创建图页才能预览结果。首次使用可从合成示例开始；具体按钮和状态含义见快速上手与完整图文手册。

## 版本与安装

**Aurora 1.0.0 Beta 1 · Windows x64 · 私有草稿 / 预发行**

- [查看本版发行草稿](https://github.com/docsun2007/Aurora-XPS-Analyzer/releases/tag/untagged-7bfd810a3a450485b714)
- [Windows x64 安装包：Aurora-1.0.0-beta.1-windows-x64-setup.exe](https://github.com/docsun2007/Aurora-XPS-Analyzer/releases/download/untagged-7bfd810a3a450485b714/Aurora-1.0.0-beta.1-windows-x64-setup.exe)
- [SHA-256 校验清单](manifests/1.0.0-beta.1/SHA256SUMS.txt) · [发行说明](release-notes/1.0.0-beta.1.zh-CN.md)

草稿及附件的可见性取决于账户权限，具有仓库只读权限不一定能查看发行草稿。请以获授权账户访问；桌面程序本身无需登录 GitHub。安装器尚未签名，请核对私有来源和校验值，遵守所在单位的安装策略。GitHub 的仓库源码压缩包是产品资料，安装请使用上述 `setup.exe`。

本候选已在 Windows 11 x64 的隔离安装环境验证代表性操作；干净机器、普通文件关联与旧版升级等仍有缺口。支持条件和实际验证范围分别见[依赖说明](docs/dependencies.zh-CN.md)、[已知限制](docs/known-issues.zh-CN.md)与[版本清单](manifests/1.0.0-beta.1/release-manifest.json)。

## 手册与示例

- **完整 PDF 手册：** [简体中文](docs/manuals/1.0.0-beta.1/Aurora-User-Manual-zh-CN-1.0.0-beta.1.pdf) · [English](docs/manuals/1.0.0-beta.1/Aurora-User-Manual-en-US-1.0.0-beta.1.pdf)
- **快速上手：** [简体中文](docs/quickstart.zh-CN.md) · [English](docs/quickstart.en.md)
- **练习资料：** [合成输入与可重开的示例工程](examples/README.md)
- **更多资料：** [PDF / DOCX 手册目录](docs/manuals/README.md) · [私有审阅与许可](licenses/PRIVATE-REVIEW.md) · [第三方告知](licenses/THIRD-PARTY-NOTICES.txt)

将示例复制到自己的可写目录再练习，保留原工程。教学中的数值确认不是对真实样品的科学批准。

## Aurora 与 Sun’s Workshop

Aurora 是 Sun’s Workshop 的 XPS 分析与绘图工具。极光、针叶林与湖面倒影构成已确定的品牌意象；工作台把数据、参数、解释和输出放在一个可以回看、继续编辑的工程中。

这里是产品介绍与使用资料入口。开发源码保存在独立的[私有源码仓库](https://github.com/docsun2007/Aurora-XPS-Analyzer-Source)，按授权访问。当前科学适用范围、文献使用边界和历史限制不因页面或仓库名称更新而改变。

## 反馈

通过 [GitHub Issues](https://github.com/docsun2007/Aurora-XPS-Analyzer/issues) 提交可复现问题或建议。请附版本、Windows 环境、操作步骤、预期与实际现象；优先使用合成复现，并在上传前移除本机路径、私人实验数据和个人参考库内容。
