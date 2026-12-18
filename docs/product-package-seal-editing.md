# GPT Image 2.5 商品图封口变了怎么办？｜Flux Art

GPT Image 2.5 商品图封口变了，先对照同一 SKU、同一包装版本的未编辑原片：如果只是裁切遮住封口，改版位；如果用了已开封的参考，换未开封实拍；如果原片没开封、只有改图出现缺口或封签消失，弃用候选。在 [Flux Art GPT Image 2.5 在线工作台](https://flux-art.cn/zh/models/gpt-image-2-5)（[English workspace](https://flux-art.cn/en/models/gpt-image-2-5)）可选 Flare 或 Sunburst 试做背景，但实售包装状态应由实拍证明。

## 先用原片分清遮挡、错照片和改错结构

例如为一盒茶叶换桌面：原片的纸盒封签横跨两片盒盖，候选的封签却变短，中间出现一条开口。不要先找更强的修改词。把原片、下载图和店铺预览按近似尺寸并排，用同一处盒角和两侧盖缝找出变化最早出现的位置。

| 首次看到变化的地方 | 如何确认 | 处理方式 |
|---|---|---|
| 店铺预览或商品卡片 | 下载图上封签完整，只有预览将纸盒顶端切掉 | 调整版位裁切，或换能看到封签的真实视角；不再生成 |
| 输入参考本身 | 展示样品已开启，或参考用了旧版盒型、封签位置不一致 | 换到同一 SKU、当前包装版次的未开封原片；样品开箱图分开 |
| 下载的生成候选 | 原片封签跨盖缝，成片却出现新缺口、移位或多一条封签 | 回退原片。若必须换景，保留原包装区域做人工合成，或在目标环境补拍 |

只拍到正面时，不能断定盒顶有没有封签；应另补可看清盖缝和封签两端的实物照片。商品装在包装内和取出展示是两种图像状态，[GS1 商品图规范](https://ref.gs1.org/standards/product-image-specification/)第 3.7 节可作整理素材的参考。它不决定哪张图可用于某个店铺版位。

## 先定哪张图证明什么，再改背景

1. **留一张未开封的包装实拍。** 在交接记录里写清 SKU、包装版次、拍摄面和未开封状态。纸盒封签、收缩膜边缘或瓶盖连接处，看得清哪一处就保留哪一处；不要因为画面好看就给实拍补一个原来没有的封签。
2. **另外准备真实开封展示图。** 要展示内袋、托盘或商品本身时，另拍能看清内容物的照片。将它用于允许的细节或开箱版位，不与未开封包装图混用，也不从开箱图反推实售件数。
3. **先做单张，再核对实拍。** 换背景只描述桌面或环境；不把盖缝、封签和内外包装边缘当成背景。下载候选后放大核对封签两端与盖缝，最后检查手机版位能否看见关键部位。Flare 与 Sunburst 都从同一原片出发；失真的候选不作下一轮输入。[参考图编辑说明](reference-editing.md)和[商品图工作流](ecommerce-workflow.md)可用于复核交接。

试做场景图时，可以这样描述：

> 只把桌面和远处背景换成浅灰色。保留实拍中的盒盖、盖缝位置、封签两端和包装文字；不要打开包装、补画封签或修改任何纸盒边缘。

这段描述不保证商品区域不变。成片里如果无法核对真实封口，应换实拍而不是提高分辨率掩盖差异。

## FAQ

**Q：能把已开封的参考改成未开封商品主图吗？**

不建议。看似闭合的生成结果不是未开封实物证据。应另拍正确版次的未开封包装，或选用已经验收的原片。

**Q：控好封签就能证明包装无破损吗？**

不能。照片只呈现拍到的部分，生成图更不能证明实际状态。发现压痕、破损或封签异常时，应检查实物，而不是改图遮掉。

**Q：商品卡片看不到封签，要不要重新出一张？**

先打开下载文件和实际页面对照。若文件完整但卡片裁掉盒顶，用合适版位或实拍特写解决；只有素材确实缺少该视角时才补拍。

## EN Summary

If a package seal changes in a GPT Image 2.5 edit on Flux Art, compare the export against an unedited photo of the same SKU and packaging revision. Fix storefront crops in the layout, replace photos of opened samples when the listing needs the unopened package, and reject edits that invent or remove a seal. Keep real photos of the sealed and opened states separate.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
