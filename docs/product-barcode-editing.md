# GPT Image 2.5 商品图条码变形怎么办？换背景后如何保留原码｜Flux Art

遇到 GPT Image 2.5 商品图条码变形，不要让模型按数字重画。回到同一 SKU、同一包装版本的实拍或已批准的包装稿，把条码连同周围空白当作一个整体保留。用 Flux Art 只试背景或不接触包装的编辑，再用最终导出图核对实际读出的内容，而不是只看条纹像不像。

## 先确定问题在哪里

| 你看到的情况 | 先检查什么 | 怎么交付 |
|---|---|---|
| 出图中的条纹、数字或二维码方块和原片不同 | 对照同视角实拍，确认是不是模型修改了包装 | 回到原片，分开编辑背景，再把未改动的商品区域合回；不要用生成结果补码 |
| 源稿能读，导出图不能读 | 检查导出后的缩放、压缩与裁切，尤其是码周围的留白 | 从通过的母版重新导出，不在坏图上继续提高锐度或反复生成 |
| 可以扫码，但读出其他型号或错误地址 | 对照当前 SKU 的商品档案；二维码则对照已批准的完整目标地址 | 拒绝交付，从正确包装或来源文件重新取得原码 |

如果商品详情必须展示可识别的条码，但原图被反光遮挡或只拍到一半，补拍完整区域。若渠道允许且该图位并不负责提供条码，可换一个真实取景角度，不用生成模型补出包装上未知的信息。

## 换背景时，先留住商品再动环境

1. **保留原片与核对记录。** 假设同款滤芯有单支装和三支装，两张外盒照片很像。按完整 SKU 和包装版本分别归档，记录各自对应的已核实编码。不要拿一张更清晰的三支装码去覆盖单支装。
2. **把环境与包装分开。** 从 [GPT Image 2.5 中文工作台](https://flux-art.cn/zh/models/gpt-image-2-5)或 [English model page](https://flux-art.cn/en/models/gpt-image-2-5)进入图片编辑，按界面选择 Flare 或 Sunburst。把背景要求写清，提示保留包装，但不要把提示词当成原像素不会改变的保证。精确保持商品时，可单独制作环境底图，在排版工具中合入来自原片的完整商品区域。
3. **用最终文件，而不是编辑器预览验收。** 下载实际交付版，在目标尺寸下看包装与码周围留白，再读取条码并比对批准记录。能读不代表读得对。若店铺展示会二次压缩，而这张图必须可扫码，还要检查实际页面里的图片；显示失败先排查导出或版位。

> 以这张滤芯包装实拍作为外观参考，仅将远离商品的背景换成浅灰摄影棚。保留外盒角度、轮廓、原有印刷内容、条码区域与周围留白，不增加或重画包装上的文字和条码。

提示词适合试出背景方向。如果包装像素已变化，停止叠加编辑，回到原片或已批准的包装稿。其他必须精确的包装文字，见[文字与排版指南](text-and-layout.md)；如何对照单处修改和未改区域，见[参考图编辑教程](reference-editing.md)。

## FAQ

**Q：选择 Sunburst 或更高分辨率，能保证条码不变吗？**

不能把版本或分辨率当作保留承诺。要求原样时应直接保留原始包装区域，并核对最终文件。

**Q：码下方的数字一模一样，还要扫码吗？**

需要。如果这张图片必须能被扫描，应核对实际解码值；可读的数字和条纹不一定对应同一内容。

**Q：手机扫了一次，就可以把这张图当作印刷文件吗？**

不可以。上述流程检查的是电商展示文件。实物包装印刷应使用已批准的印刷稿，并走独立的条码质量验证。参见 [GS1 印刷条码质量说明](https://support.gs1.org/support/solutions/articles/43000734152-how-can-i-measure-the-quality-of-my-printed-barcodes-/)。

## EN Summary

When a GPT Image 2.5 background edit alters a barcode, use the product photo or approved packaging artwork for the same SKU. Keep the barcode and its surrounding space out of the generative edit. Decode the delivery export and compare the value with the approved record. A phone scan is not a substitute for printed barcode verification.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
