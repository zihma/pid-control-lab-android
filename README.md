# 控制实验室安卓版

在安卓手机上拖动滑块，观察 PID 阶跃响应与倒立摆回正过程。仿真引擎内置于安装包，可以离线使用。

**[下载 Android APK](https://github.com/zihma/pid-control-lab-android/releases/latest/download/ControlLab-1.0.0.apk)** · [查看 v1.0.0 发布页](https://github.com/zihma/pid-control-lab-android/releases/tag/v1.0.0) · [打开网页版](https://pid-motion-lab-r6m9.zihma.chatgpt.site/)

## 安装与使用

下载 APK 后，在安卓手机的文件管理器中打开，按系统提示安装“控制实验室”。安装要求为 Android 8.0 或以上，页面由 Android System WebView 渲染，建议保持 WebView 已更新。

- **PID 参数分析**支持拖动 Kp、Ki、Kd 实时调参，比较 P、I、D 与组合控制，查看超调、上升时间及 2% 调节时间。
- **倒立摆回正**支持调整自然频率、阻尼比和初始角，观察摆角、施力和小车位移。默认从 10° 静止释放，反向峰值约 0.152°，调节时间约 0.377 s。
- 点击“导出 CSV”或“保存矢量图”，在系统文件选择器中选择保存位置。

v1.0.0 已在 Android 15 模拟器中验证断网运行、触屏调参和文件导出。安装包的 SHA-256 可在发布说明中核对。
