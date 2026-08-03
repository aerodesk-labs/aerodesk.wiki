# 关键风险与对策

| 风险 | 影响 | 对策 |
|---|---|---|
| iOS 无输入注入 API | iOS 不能做被控端 | 明确产品边界：iOS 仅观看端 |
| HarmonyOS 注入需系统权限（INTERCEPT_INPUT_EVENT） | 普通应用不可注入 | 企业签名/系统应用通道；先做观看端 |
| HarmonyOS WebRTC 原生支持有限 | 不能直接用系统 WebRTC | str0m Rust 核心编译 ohos；NAPI 桥接 |
| Slint 未官方支持 ohos target | 鸿蒙 UI 交付风险 | ArkTS 原生壳 + Rust NAPI，UI 设计保持 Slint 可迁移 |
| Web 被控端不可能 | 浏览器不能作为被控端 | 产品定义明确；Web 仅观看端 |
| Wayland 采集/注入 | Linux 兼容性 | PipeWire portal + XWayland 回退 |
| 硬件编码器 AV1 覆盖不均 | 老设备无法 AV1 | HEVC/H.264 自动降级链 |
| HEVC 专利授权费 | 商业化成本 | AV1 优先策略 + 法律评估 |
