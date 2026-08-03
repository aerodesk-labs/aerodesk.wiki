# 代码复用策略

```
aerodesk-core（crate，平台无关）        ← 服务端与客户端共享 str0m 依赖与 BWE 修复
  ├─ rtc_endpoint：发布/观看端点（str0m）
  ├─ media_pipeline：帧↔RTP 抽象（编码器/解码器 trait）
  ├─ input_protocol：输入事件编解码（版本化协议）
  └─ signaling_client：信令 + TURN 凭证
平台适配 crates（薄）：
  aerodesk-windows / aerodesk-macos / aerodesk-linux / aerodesk-android
  / aerodesk-ios / aerodesk-ohos（web 为 JS 侧）
服务端 crates：
  aerodesk-signal（信令 + JWT/TLS）＋ aerodesk-sfu（SFU）
  aerodesk-protocol：服务端与客户端共享的协议/媒体类型定义
命令行工具：
  aerodesk-cli
```

**原则**：协议内核一份；媒体管线抽象一份；平台差异全部收敛到适配器 trait；输入协议一份定义（各平台只实现注入/捕获）。
