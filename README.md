# A Flash of Blue

![A kingfisher follows a silver minnow, disappears beneath the river and flies back to a maple branch](preview.gif)

**Where did the minnow go?** Watch the space between the two sets of ripples. [12-second film](demo.mp4) · [中文](README.zh-CN.md) · [Vision-to-code prompts](prompts.md)

## Stop the dive

[Download the ZIP](https://github.com/Haihe2026/llada-3-air-kingfisher/archive/refs/heads/main.zip), unzip it and open [index.html](index.html) in a modern browser. The illustration runs offline in one file. The timeline accepts touch, a mouse or arrow keys. Motion starts paused if you prefer reduced motion.

| Pose | Time | Look for |
| --- | --- | --- |
| Look | 0.32 s | Follow the bill down to a flash of silver on the right. |
| Dive | 3.90 s | The feathers fold close to the back just before impact. |
| Catch | 6.54 s | The fish has turned upright. It now moves with the bill. |
| Return | 11.67 s | The bird faces the opposite way on the same branch. |

Pause anywhere. **Save layered SVG** freezes the current pose into a standalone vector illustration. Open it in a vector editor and select the `bird`, `bough` or `plants` group. Keep definitions and clipping paths when you edit. **Save PNG** gives you a flat 1280 × 720 frame. The animation lives in the HTML. The silent MP4 is a 25 fps render of that timeline.

## Make a two-frame story

[Look](before.png) and [Return](after.png) share a camera position. Open [Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=kingfisher&utm_campaign=before-after-studio), choose both PNGs, pick **Side by side**, then **Adjust individual images** and **Show whole image** if needed. Export a comparison PNG. With your own photos, try a fixed camera and move one tiny object from the background to the foreground. Can someone explain what happened between the shots?

The comparison tool works with stills. Use the offline file for the wing movement, splash and vector export. [Explore more motion studies](https://github.com/Haihe2026/awesome-ai-motion-examples).

## LLaDA3.0-Air-Preview exercise

InclusionAI's [project demonstrations](https://www.inclusion-ai.org/LLaDA3.0/) include visual briefs translated into editable SVG and interactive web pages. Try reconstructing one frame from the PNG, then compare the proposed layer structure with the hand-built SVG. The [model card](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview) describes a vision-language preview. Its published SGLang setup uses Linux and four GPUs with BF16 and FlashAttention-3 support.

Teruns drew and animated this scene in code. No model was run to make the artwork. The prompts are original exercises with untested model outputs. No keys, packages or inference are required for the local scene.

[MIT](LICENSE) covers the original code, prompts and media here. The referenced model and external services have their own terms.
