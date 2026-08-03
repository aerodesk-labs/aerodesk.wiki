# 技术选型（决策记录）

| 层 | 选型 | 理由 |
|---|---|---|
| 协议核心 | **str0m（含 bwe-fixes fork，pin 7db621f）** | SFU 与客户端同栈；纯 Rust 全平台（含鸿蒙 aarch64-unknown-linux-ohos） |
| 客户端 UI | **Slint**（Rust 原生，备选 ArkTS 原生壳） | 与 Rust 核心零 FFI 桥接；Win/macOS/Linux/Android/iOS/Web(WASM) 官方支持；HarmonyOS 用 ArkTS 壳兜底（2026-08 决策：不用 Flutter） |
| 服务端 SFU | 自研 aerodesk-sfu（多核分片架构） | PulseBeam 已证明该路线 |
| TURN | coturn | 标准、成熟、REST 凭证 |
| 编码（发布端） | **AV1 优先 → HEVC → H.264 兜底**（平台硬件编码器） | AV1 免专利费；HEVC 兼容 iOS；H.264 老设备兜底 |
| 解码（观看端） | 平台硬件解码（DXVA/VideoToolbox/MediaCodec/VAAPI/鸿蒙） | 4K60 必需 |
| 输入事件协议 | 统一定义：鼠标/键盘/触控/滚轮/剪贴板/文件拖拽 | 平台无关，版本化 |
| 信令 | WSS + JSON（房间/认证/ICE 交换） | 已独立为 aerodesk-signal |

## 质量目标（验收口径）
- p99 抖动 <2ms
- 端到端延迟 40-80ms@4K60
- 真机冒烟矩阵全绿
