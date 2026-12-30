# From a river still to editable layers · 从河岸静帧到分层图

These prompts are exercises for [LLaDA3.0-Air-Preview](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview) or another vision-language coding model. They have not been run. The working example in this folder is original Teruns code. Use only the supplied artwork or your own images. Inspect proposed markup and code before opening it.

## 1 · Rebuild one still

Attach `before.png`. Keep the SVG from the local player aside for comparison.

> Read this 1280 × 720 illustration as a set of depth planes. Return one standalone SVG with that viewBox. Preserve the slant of the bill, the white patch below the eye and the gap between the distant hills. Give the water, perch, kingfisher, minnow and reeds separate named groups. Use paths for the silhouettes. Keep the fish editable without moving the highlights on the river. Use only internal references. No scripts, external assets, embedded bitmaps or text.

**Check** at 360 px. Can you find the fish without magnifying the image? Hide the bird group and check that the branch remains intact.

## 2 · Explain the missing action

Attach `before.png` and `after.png` in order.

> Separate direct observations from inference. Identify three fixed landmarks in normalized coordinates and track the small silver subject between frames. Propose four intermediate poses for a twelve-second sequence. For each, name the moving group, its pivot, what occludes it and when it changes parent. Keep the return camera aligned with the opening.

**Check** whether the proposed timeline ever shows two fish. In the supplied file, `quarry` fades at entry and `catch` becomes visible on the bill after the bird has gone below the waterline.

## 3 · Add a field marker

> Given the SVG and the render function, propose a small local HTML patch that adds a keyboard-accessible button to mark the first point of contact between the bill and the water. Derive the point from the bill tip and the current transforms. Place the marker in a separate overlay outside the exported SVG. Pause on contact and hide the marker on replay. Return a minimal diff and three checks. No remote libraries or requests.

**Check** one touch viewport and one desktop viewport, then export a still and confirm that the marker is absent.

## 中文练习

以下为未调用模型的原创提示词。输入仅用仓库附图或自己的素材，检查代码后再本地打开。

1. 附上 `before.png`。请按景深把画面分成命名组，输出单个 1280 × 720 SVG。保留喙的斜率、眼下白斑和山谷缺口。水面、树枝、鸟、鱼与前景芦苇能单独编辑。只用内部引用与矢量路径，无脚本、外部资源、位图和文字。缩到 360 像素检查银鱼是否仍可辨，隐藏鸟后树枝是否完整。
2. 依次附上 `before.png` 和 `after.png`。区分可见事实与推测。用归一化坐标标出三个固定地标，追踪银色小物件。为 12 秒短片设计四个中间姿势，写出分组、转轴、遮挡以及更换父组的时机。检查是否出现两条鱼，结尾机位须与开场对齐。
3. 附上 SVG 和渲染函数。请给一份最小 HTML 修改，增加键盘可用的入水观察按钮。依照喙尖与坐标变换求第一次接触水面的位置，暂停并在导出 SVG 之外显示标记，重播时隐藏。禁用联网与外部库。分别检查触屏、桌面和导出静帧，确认标记没有混入文件。
