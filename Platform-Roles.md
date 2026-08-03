# 平台角色矩阵（硬约束）

| 平台 | 被控端（采集+编码+输入注入） | 观看端（解码渲染+输入捕获） | 说明 |
|---|---|---|---|
| Web/浏览器 | ❌ 沙箱无注入，getDisplayMedia 受限 | ✅ | 只能做观看端 |
| Windows | ✅ DXGI + NVENC/QSV/AMF + SendInput | ✅ | 首选被控端 |
| macOS | ✅ ScreenCaptureKit + VideoToolbox + CGEvent(辅助功能授权) | ✅ | 首选被控端 |
| Linux | ✅ PipeWire/XRandR + VAAPI/NVENC + XTest/uinput | ✅ | Wayland 需 portal |
| Android | ⚠️ MediaProjection + MediaCodec + AccessibilityService（需用户授权） | ✅ | 可被控，体验受授权限制 |
| iOS | ❌ 无公开全局输入注入 API | ✅ | **只能观看端** |
| HarmonyOS | ⚠️ AVScreenCapture + 硬编 ✅；注入需系统权限（INTERCEPT_INPUT_EVENT） | ✅ | 注入权限是风险项 |
| 将来桌面版 | 复用桌面三平台能力 | ✅ | 多显示器/触屏优化 |

**结论：产品形态 = "桌面/部分移动端作为被控端，全平台作为观看端"；Web 与 iOS 永不作为被控端。**
