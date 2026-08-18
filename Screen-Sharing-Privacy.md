# 屏幕共享隐私方案：只让远端看到该看的内容

> 状态：设计稿（待开发）
> 日期：2026-08-18
> 关联：[[Architecture|总体架构]] / [[Risks|关键风险]]

## 1. 背景与目标

### 1.1 背景
远控/投屏时，宿主端（macOS）只希望远端看到**指定的窗口/内容**，其余内容（隐私窗口、密码框、后台界面）不得泄露。AeroDesk 已具备自研 SFU 推流链路（str0m/WebRTC），缺的是"共享内容的可控性"。

### 1.2 目标
| 级别 | 目标 |
|---|---|
| P0 安全 | 远端拿不到任何未经授权的像素——**架构保证，而非用户约定** |
| P1 体验 | 共享目标选择直观（窗口/App/区域三档）；宿主端实时预览"远端看到的画面" |
| P2 审计 | 共享会话全程可审计，与现有命令审计（cmd-audit）打通 |
| 非目标 | 不替代系统"屏幕录制"权限；不做恶意样本/入侵防护 |

## 2. 总体原则

1. **最小采集范围**：默认窗口级共享，而非全屏；能采窗口就不采屏幕。
2. **脱敏在发送端**：所有裁剪/模糊/遮盖/水印在**宿主端编码前**完成，远端无任何开关，架构上不可绕过。
3. **熔断优先**：一键断流 + SFU 踢订阅者，毫秒级生效。
4. **一切可审计**：共享开始/目标/规则/接收者/停止均留痕。
5. **权限最小化**：共享画面**不自动**附带输入注入/剪贴板权限。

## 3. 总体架构（数据流）

```
宿主端 macOS（AeroDesk Desktop）
  共享目标选择（SCShareableContent 枚举窗口/App/显示器）
  → SCStream 采集（ScreenCaptureKit，需"屏幕录制"TCC 权限）
  → 原始帧 CVPixelBuffer
  → 脱敏管线 RedactionPipeline（宿主端强制，远端不可绕过）
      规则引擎（窗口规则 / 区域规则 / 内容规则 / 水印规则）
      裁剪 sourceRect → 模糊/遮盖/替换（vImage / CoreImage）
      水印叠加（会话ID / 接收者标识 / 时间戳）
  → VideoToolbox 硬编 H.264/HEVC
  → WebRTC/RTP 推流（现有通道）
  → aerodesk-sfu（relay / 按需录制 / 踢订阅者）
  → 远端客户端（Android viewer / 其他端 / AI agent）：仅解码渲染

控制面：
  signal（/ws）：共享会话参数下发（目标清单、规则版本、权限开关、水印配置）
  审计：共享事件写入 cmd-audit 同体系（或独立 audit 流）
  熔断：宿主端 stream.stop() + SFU /session/kick
```

## 4. 分层设计

### L1 采集范围控制（系统能力，第一道闸门）

枚举窗口：`SCShareableContent.current`（macOS 12+）。

| 共享模式 | API | 效果 |
|---|---|---|
| 单窗口 | `SCContentFilter(desktopIndependentWindow:)` | 远端只可能看到这一个窗口 |
| 单 App 多窗口 | `SCContentFilter(display:excludingApplications:)` | 只看某 App 的所有窗口 |
| 全屏白/黑名单 | `SCContentFilter(display:excludingWindows:excludingApplications:)` | 排除指定窗口/App |
| 区域裁剪 | `SCStreamConfiguration.sourceRect` | 物理裁剪到指定区域 |

交互与约定：
- 共享选择器 UI 提供三档：**仅此窗口 / 整个 App / 整个屏幕**，默认"仅此窗口"。
- 记录"最近共享窗口"，下次一键复用。
- 不可采集的内容（受保护窗口、某些全屏层）要**明确提示不可共享**，禁止静默降级。
- 窗口级采集在 macOS 14+ 稳定；`sourceRect` 需 macOS 12+。

### L2 脱敏管线（强制，核心）

管线顺序：**采集帧 → 规则匹配 → 处理 → 编码**，处理后的帧才允许进编码器。

| 规则类型 | 描述 | 实现 |
|---|---|---|
| 区域规则 | 矩形/圆角区域强制模糊或遮盖（密码框、聊天列表、地址栏） | vImage / CoreImage |
| 窗口规则 | 整个窗口对远端不可见 → 替换为占位色块/模糊 | 按窗口 ID 匹配 |
| 内容规则（P2） | OCR/正则命中敏感内容（手机号/身份证/金额）→ 自动模糊 | Vision + vImage |
| 水印规则 | 叠加会话ID + 接收者标识 + 时间戳，防录屏溯源 | 编码前合成 |

工程要点：
- 用 `CVPixelBuffer` 逐帧处理；局部模糊 1080p < 2ms，裁剪近零开销，60fps 可行。
- 规则**由信令下发、宿主端强制执行**；远端无任何"关闭脱敏"的通道。
- 脱敏管线做成独立模块（`RedactionPipeline`），便于单测与审计（记录每次规则命中）。

### L3 会话管控与审计

- **共享预览**：宿主端小窗实时显示**脱敏后**画面（= 远端看到的），并常驻"正在共享"指示。
- **一键熔断**：`stream.stop()` + 调 SFU `POST /session/kick?room=…&client=…`；SFU 停止转发该 track。
- **权限开关**（默认全关，独立授权）：画面只读 / 允许鼠标键盘 / 允许剪贴板。
- **审计事件**（写入 cmd-audit 同体系）：
  - `share_started`：会话ID、目标窗口清单、规则版本、接收者、时间
  - `share_redaction_hit`：规则命中计数（可选，防"漏脱敏"）
  - `share_stopped` / `share_kicked`
- **录制合规**：`/record/*` 录制的天然是**脱敏后**码流，无需额外处理。

## 5. 与 AeroDesk 现有组件对接

| 组件 | 对接方式 |
|---|---|
| 传输 | 复用现有 WebRTC/str0m 推流通道与 SFU relay，**不新增协议** |
| signal | `/ws` 会话参数扩展：share 目标清单、规则版本、权限开关、水印配置 |
| sfu | 复用 `/session/kick` 做熔断；录制走现有 `/record/*` |
| 审计 | 事件模型复用 cmd-audit，新增 `share_*` 事件类型 |
| 命令执行 | 与共享严格分离：输入注入走独立授权，不随共享自动开启 |
| AI/MCP | AI agent 作为"受限接收者"接入同一通道，强制走脱敏 + 只读 |

## 6. 威胁模型与安全边界

- **假设**：宿主端可信；SFU/信令可信；**远端不可信**（可能被攻破/篡改/录屏）。
- **推论**：脱敏必须做在宿主端编码前；权限在信令层强校验；SFU 只转发已授权的 track。
- **边界**：用户收回"屏幕录制"权限 → 采集自动停止，不得降级走旧 API/其他通道补采。
- **不做**：不承诺防"拍照翻拍"物理侧信道；水印只能溯源，不能阻止。

## 7. 权限与合规

- TCC："屏幕录制"权限（Screen Capture）。
- macOS 版本依赖：窗口级采集 14+；`sourceRect` 12+；脱敏管线纯用户态无内核依赖。
- 合规卖点：最小化采集、本地处理、全程审计、一键熔断、水印溯源——满足等保/金融/政务取证诉求。

## 8. 分阶段落地

| 阶段 | 内容 |
|---|---|
| **P0 MVP** | 窗口级共享 + 区域裁剪 + 一键熔断 + 宿主端共享预览 |
| **P1** | 脱敏管线（区域模糊/窗口隐藏/水印）+ 规则下发 + `share_*` 审计事件 |
| **P2** | 内容级敏感检测（OCR）+ 多接收者差异化水印 + AI agent 受限会话 |
| **P3** | Android viewer 体验完善、性能调优（可变帧率/ROI 降采样）、合规材料 |

## 9. 风险与备选

| 风险 | 应对 |
|---|---|
| ScreenCaptureKit 兼容性（macOS 14/15/26 差异） | 维护版本矩阵 + 降级为"窗口级→区域级"能力提示 |
| 受保护内容无法采集 | 明确提示，禁止静默降级 |
| 全屏+大面积模糊低端机掉帧 | ROI/降采样/降低帧率，模糊区域外全速 |
| 私有 API 稳定性 | 不使用 CGVirtualDisplay 等私有 API（虚拟显示器仅用于"无头多屏"场景，与本方案解耦） |
| 规则漏配导致泄露 | 默认"无规则不全屏共享"；敏感窗口黑名单内置；redaction_hit 审计 |

## 10. 附：最小实现清单（开发时参考）

**Swift 宿主端模块**
- `ShareTargetPicker`：枚举/选择窗口、App、屏幕（SCShareableContent）
- `CaptureSession`：SCStream + 配置（分辨率/帧率/sourceRect）
- `RedactionPipeline`：规则引擎 + vImage/CoreImage 处理，输出处理后 CVPixelBuffer
- `WatermarkOverlay`：会话水印合成
- `EmergencyStop`：熔断（本地 stop + 通知 SFU kick）
- `SharePreview`：宿主端"远端视角"实时预览

**Rust 侧**
- signal：share 会话参数字段 + 权限校验
- sfu：复用 kick / record，无协议改动
- audit：`share_*` 事件类型

**测试要点**
- 脱敏不可绕过：静态（管线顺序审查）+ 动态（注入敏感帧验证输出帧已处理）
- 熔断延迟：stop→SFU 停转发 < 1s
- 录制合规：/record 产物 = 脱敏后画面
- 权限回收：TCC 收回后采集立即停止
