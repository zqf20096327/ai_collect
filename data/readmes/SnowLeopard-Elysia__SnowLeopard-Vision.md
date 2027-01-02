<p align="center">
  <img src="assets/slv-v27.SX71w65h_Z172g58.png" alt="SnowLeopard Vision" width="80" height="80">
</p>

<h1 align="center">雪豹视觉 · SnowLeopard Vision</h1>

<p align="center">
  <img src="https://img.shields.io/github/v/release/SnowLeopard-Elysia/SnowLeopard-Vision?style=flat-square&amp;label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC" alt="最新版本">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2376bc?style=flat-square&amp;logo=windows&amp;logoColor=white" alt="支持系统">
  <img src="https://img.shields.io/github/downloads/SnowLeopard-Elysia/SnowLeopard-Vision/total?style=flat-square&amp;label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD" alt="累计下载">
  <img src="https://img.shields.io/badge/许可-免费使用-2f855a?style=flat-square" alt="使用许可">
</p>

<p align="center">
  面向 Windows 的本地 AI 影像与音频工具，支持图片与视频超分、补帧、马赛克优化、音频转换和音轨替换。
</p>

<p align="center">
  <a href="https://snowleopard-elysia.github.io/SnowLeopard-Vision/">官方网站</a> ·
  <a href="https://snowleopard-elysia.github.io/SnowLeopard-Vision/#samples">效果对比</a> ·
  <a href="https://snowleopard-elysia.github.io/SnowLeopard-Vision/#workflow">使用流程</a>
</p>

## 下载 V2.7

| 内容 | 下载地址 |
| --- | --- |
| Windows 安装版 / 免安装版 | [夸克网盘](https://pan.quark.cn/s/651318caa8ea) · [百度网盘](https://pan.baidu.com/s/1tH8gOwpCReFshZwrHyfxcw?pwd=daq2) · [迅雷网盘](https://pan.xunlei.com/s/VPAEUs3Xe8vvuaseUVrm2iHjA1?pwd=jmsv) |
| 额外内容离线包 | [下载离线包](https://pan.xunlei.com/s/VPAEex92ND5-MpCfEDDvyzSrA1?pwd=ksrc) |
| 历史版本 | [查看历史版本](https://pan.quark.cn/s/5c9e76dfb5ce) |

安装版与免安装版任选其一。覆盖升级前请关闭 SLV，安装时选择原目录即可保留已安装的额外组件。免安装版请完整解压后运行 `SnowLeopard Vision.exe`。

SPAN 2× 和 4× 已内置。其他模型和运行环境可在「官网与下载」中按需下载。离线安装时，点击对应组件的「本地安装」，直接选择 ZIP 文件即可。

<p align="center">
  <img src="assets/readme-showcase-v24.png" alt="超分效果对比：左侧为原图，右侧为 Real-CUGAN 4 倍超分结果" width="960">
</p>

## V2.7 更新说明

- **马赛克优化**：接入 Lada，可按显卡类型下载对应组件。
- **实时预览**：处理时可对比原画、拖动分割线和定格画面。
- **超分与补帧**：新增原生 SPAN 4×，按倍率自动选择 2× 或 4× 模型。RIFE 4、4.6 的整数倍补帧支持 TensorRT 加速。
- **推理性能**：优化 Real-CUGAN Pro 全系列和 Anime4K，部分显卡的处理速度提升约两倍。并发推理提供默认、保守、稳定、激进四档，部分模型支持自适应分块。进度页显示实际生效的 Jobs 和 Tile 参数。
- **批量队列**：运行时可追加任务、删除等待任务，或取消并跳过当前任务。追加任务沿用已应用的设置，任务完成后可自动打开成品文件夹。
- **组件安装与稳定性**：内置 7-Zip，解决部分系统组件解压失败的问题。优化显存不足时的自动降档重试、断点续跑、色彩与格式转换，修复部分黑块、闪黑、彩噪及运行库加载异常。
- **界面**：更新应用图标，优化界面细节，修复其他已知问题。

## 仓库说明

本仓库用于维护 SnowLeopard Vision 官方网站、公开说明和版本发布，不包含应用程序源代码。

应用调用或依赖 FFmpeg、Real-ESRGAN、RIFE / rife-ncnn-vulkan、ncnn 和 Vulkan 等第三方能力，相关组件的版权与许可证归各自作者和项目所有。

## 使用与转载声明

SnowLeopard Vision 由 **雪豹·Elysia** 开发，所有功能免费使用。

允许免费转载原始安装包、免安装压缩包、官方网站链接和 GitHub Release 链接。未经作者书面许可，禁止收费销售、捆绑售卖、冒充作者发布、移除作者署名或替换版权声明。

完整声明见 [NOTICE.md](NOTICE.md) 和 [LICENSE](LICENSE)。
