# AeroDesk 产品决策记录

AeroDesk 全平台远程桌面（WebRTC SFU + Rust 客户端核心）的产品决策与背景文档。

**任务跟踪不在这里**：
- Issues：<https://github.com/aerodesk-labs/aerodesk/issues>
- Projects 看板：<https://github.com/orgs/aerodesk-labs/projects/1>
- 代码与快速上手：仓库 [README](https://github.com/aerodesk-labs/aerodesk#readme)

## 页面导航

- [[Platform-Roles|平台角色矩阵（硬约束）]]
- [[Architecture|总体架构]]
- [[Tech-Selection|技术选型（决策记录）]]
- [[Risks|关键风险与对策]]
- [[Code-Reuse|代码复用策略]]
- [[Pitfalls|已踩坑记录（平台适配必读）]]
- [[Screen-Sharing-Privacy|屏幕共享隐私方案（只让远端看到该看的内容）]]
- [[Feature-Gap|功能差距分析（vs 主流商业远控）]]
- [[AI-Audit|AI 审计方案（MCP 高危操作识别）]]

## 最近更新

- **2026-08-18**：新增[[AI-Audit|AI-Audit]]——MCP 本地 LLM 识别高危远程操作，规则引擎兜底 + AI 降噪标注。

- **2026-08-18**：新增[[Feature-Gap|Feature-Gap]]——按协作/运维/安全/网络/平台五类与主流商业远控对标，附 P0–P2 补差路线图。

- **2026-08-18**：新增[[Screen-Sharing-Privacy|Screen-Sharing-Privacy]]——窗口级共享 + 发送端脱敏管线 + 熔断/审计。

- **2026-08-03**：Web 端架构修订——浏览器原生 WebRTC（弃用 Slint/WASM，PR #16 已合并）；桌面 UI 完善（#22–#25）；服务端收口完成（#5 关闭）。
