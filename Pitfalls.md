# 已踩坑记录（平台适配必读）

> 每条都对应过真实 bug，Windows/Linux/Android/鸿蒙解码器实现前先读一遍。

1. **VideoToolbox H.264 硬解对 AnnexB 末 NAL 截断极敏感**：解析器必须保留最后一个
   NAL 的完整尾部（含 CABAC 收尾字节），截断 2-3 字节即稳定报
   `kVTVideoDecoderMalfunctionErr(-12909)`（与 profile/SEI/多 slice 无关）。
   回归测试：`parses_last_nal_without_truncation`。
2. **x264 输入必须是 4:2:0**：直接喂 RGB 会编码成 High 4:4:4（SPS profile_idc=0xF4），
   VideoToolbox 不支持。`X264Encoder` 已内置 RGB24→I420 转换（BT.601）。
3. **实时编码不要用帧级多线程**：x264 帧线程会缓冲前若干帧导致首帧延迟；
   软编路径固定单线程单 slice（输出确定且立即出帧）。
4. **SEI 不进解码样本**：x264/ffmpeg 的 buffering_period/pic_timing SEI（数百字节）
   在部分硬解上会触发 -12909；解码样本只含 VCL NAL（1..=5），SPS/PPS 走 format description。
