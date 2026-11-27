# 依赖与输入格式

[English](dependencies.en.md) · [返回说明](../README.zh-CN.md)

| 数据或用途 | 本版边界 |
| --- | --- |
| Windows | 目标 Windows x64，实测组合见发行清单 |
| CSV | 使用清楚表头与数值列，核对 BE/eV、强度、谱区 |
| VAMAS / NPL | 有限 NORM/REGULAR 数据合同 |
| XLS | 经核实的源表结构，普通 XLSX 输出不是通用输入 |
| DAT / AVG | DAT 限定作者格式，AVG 限受支持单层结构，核对能轴 |
| VGD | 自动官方 BE 路径绑定 Avantage 6.10.0.59、经检查的签名和摘要、Excel COM 与可交互桌面。仅 KE 可保留预览 |
| .xpsproj | 使用打开工程。受支持旧单谱 JSON 使用导入旧单谱工程并另存 |
| .xlsx、PNG | Aurora 可生成。查看可用兼容阅读器 |
| .opju | 需要本机已注册的 Origin COM，最低版本检查为 Origin 2023。历史实测主要为 2026，候选验证另见发行清单 |
