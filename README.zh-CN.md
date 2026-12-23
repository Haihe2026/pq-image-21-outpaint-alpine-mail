# Alpine Mail

![动画预览](preview.gif)

[有声短片](demo.mp4) · [大图](example.png) · [创作提示](prompts.md)

一张明信片向两侧展开，邮车穿过雪山下的拱桥。Postcard 回到开场，Valley 跳到列车穿过山谷的时刻。

下排三个按钮都取出发时的同一帧。Crop 是 704 × 800 的原图，Gray canvas 把它放在 1440 × 800 的画布正中，两侧各留 368 像素的纯灰 RGB (128, 128, 128)。保留 PNG 和清晰的边界。Uncut 是同一时刻的完整原画。

另行试用时，将 Gray canvas 导出的文件交给模型卡中的流程，按说明添加场景词。用 Uncut 对照两侧桥墩、岸线和车窗的间距，扩出的风景可以有多种答案。[Comfy 版本](https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint-Comfy) 属于同一组发布，使用前核对底模与许可。影片用活动边框揭开原画，请勿把带边框的静帧当成输入。

### 离线播放与对照

下载 [index.html](index.html) 原文件，用电脑或手机浏览器打开。点画面暂停，拖进度条或聚焦后用方向键逐帧看。开启减弱动态效果时点 Play 播放。Sound 开关配乐，Save PNG 保存当前画面。

要做一张并排图，把[开场](before.png)和[第二视角](after.png)放进 [Teruns 前后对比工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=alpinemail&utm_campaign=before-after-studio&utm_content=before-after-studio)，选择 Side by side，分别调整两张图使其完整显示，再导出 PNG。在线工具只负责拼图，场景、动画和音乐都由本地代码生成。

这是针对 [P-Q-Image-2.1-Outpaint](https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint) 的独立创作练习。片中画面均为程序原创，未调用该模型。离线操作无需账号或密钥。[MIT 许可](LICENSE) 仅覆盖本仓库原创内容。外部模型与服务按各自条款使用。
