# 翠鸟掠水 · A Flash of Blue

![翠鸟从枫枝俯冲入水，衔着银鱼飞回](preview.gif)

**银鱼去了哪里？** 留意水面先后泛起的两圈涟漪。[12 秒短片](demo.mp4) · [English](README.md) · [图生代码练习](prompts.md)

## 停在入水前一瞬

[下载 ZIP](https://github.com/Haihe2026/llada-3-air-kingfisher/archive/refs/heads/main.zip)，解压后用现代浏览器打开 [index.html](index.html)。整幅画能离线运行。触摸、鼠标或方向键都能调节时间。系统开启减少动态效果时，初始画面暂停。

| 定格按钮 | 时间 | 观察重点 |
| --- | --- | --- |
| Look | 0.32 秒 | 顺着长喙往右下看，水中有一抹银色。 |
| Dive | 3.90 秒 | 入水前，翼羽贴回背部。 |
| Catch | 6.54 秒 | 银鱼已转成竖向，随鸟喙移动。 |
| Return | 11.67 秒 | 翠鸟回到同一根树枝，朝向反了过来。 |

任意暂停后点 **Save layered SVG**，得到一张可独立打开的矢量静帧。在矢量编辑器中找到 `bird`、`bough`、`plants` 等分组，修改时保留定义和裁切路径。点 **Save PNG** 保存 1280 × 720 平面图。动态时间轴在 HTML 中，静音短片以每秒 25 帧录制。

## 用两幅画讲完故事

[出发前](before.png)和[飞回来](after.png)使用同一机位。打开[双图对比](https://teruns.com/before-after-studio?utm_source=github&utm_medium=kingfisher&utm_campaign=before-after-studio)，选入两张 PNG，点 **Side by side**，在 **Adjust individual images** 中勾选 **Show whole image** 完整显示，导出对照图。也可以固定手机拍两张自己的照片，把一个小物件从远处移到近处。只看两张图，朋友能猜出中间发生了什么吗？

站内工具只做静帧比较。振翅、水花和分层 SVG 保存由离线页面提供。[继续看动效案例合集](https://github.com/Haihe2026/awesome-ai-motion-examples)。

## LLaDA3.0-Air-Preview 练习

InclusionAI [官方演示](https://www.inclusion-ai.org/LLaDA3.0/)展示了从视觉稿到分层 SVG 和交互网页的用法。可尝试仅凭一张 PNG 重建画面，再与自绘 SVG 对照分组。[模型卡](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview)提供视觉语言预览模型的部署说明，示例环境为 Linux 和四张支持 BF16 与 FlashAttention-3 的 GPU。

画面和动画由 Teruns 用代码原创。制作过程未运行模型，提示词为练习稿，未实测模型输出。本地观看和保存不需要密钥、依赖包或推理服务。

[MIT 许可](LICENSE)覆盖本仓库原创代码、提示词和媒体。模型与外部服务另有各自的条款。
