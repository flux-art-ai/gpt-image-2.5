# GPT Image 2.5 商品图倒影：换背景后像多了一件怎么办？｜Flux Art

遇到 GPT Image 2.5 商品图倒影看起来像第二件商品，先把原片和下载图缩到店铺卡片大小，检查倒影是否仍连着镜面或台面，以及商品实际卖几件。如果一眼看成套装，主图优先换成无镜面的实拍，或在 Flux Art 从原片试做哑光布景。只有能明确看出是倒影、并且不影响理解件数的图，才考虑用作场景图。

## 先判断「多出来的那一件」是什么

例如，一支喷雾瓶放在亮面台座上。镜面中的瓶底和实物底部相邻，倒影只在台座范围内，通常容易辨认。若候选在瓶旁多出一支直立、另有接触阴影的瓶子，就不能把它当倒影接受。

| 画面现象 | 怎么核对 | 下一步 |
|---|---|---|
| 原片有倒影，编辑后仍在反射面内 | 对照台面边界、瓶底接触位置及同机位实拍 | 详情页场景图可保留；缩略图误导件数时换主图 |
| 原片只有一件，下载图却新增一个独立轮廓 | 查第二个轮廓是否另有底部接触点，或越过了反射面的边缘 | 丢弃候选。从同一张原片与无道具布景重新开始 |
| 要去掉台面倒影，但商品本身是亮面 | 分开看台面下方的倒影、瓶身本来的高光和材质 | 只改台面；瓶身被抹成哑光时回退，不把材质改变当成去倒影 |

## 一次只换承托面

1. 准备同一 SKU 的未裁切实拍。只卖一件时，找一张在无镜面台面拍摄、且瓶盖、标签和轮廓均清楚的替代图，同时核对该规格的实际销售件数。
2. 打开 [GPT Image 2.5 图片编辑](https://flux-art.cn/zh/models/gpt-image-2-5)（[English](https://flux-art.cn/en/models/gpt-image-2-5)），从同一原片选 Flare 或 Sunburst。只需要哑光台面时，先用文字而不是含有另一件商品的场景参考。例如：

   > 只把喷雾瓶下方的亮面台座替换为浅灰哑光台面。去掉台面映出的瓶形倒影，保留单支实拍喷雾瓶、瓶盖、标签、瓶身原有光泽和自然接触阴影。不添加第二支瓶子或配件。

3. 下载后先放大查原有标签、材质和底部接触边缘，再按店铺实际卡片大小复看件数。若编辑改变了瓶身，回到原片，用无镜面替代图或手工合成。不要从已经画出第二件商品的版本继续补修。

## FAQ

**Q: 是不是所有倒影都该去掉？**

不必。可辨识的真实倒影可以服务场景表达。若商品卡片会让人误以为买到两件，优先换成件数清楚的图。

**Q: 把台面倒影去掉，为什么还要保留瓶身高光？**

台面倒影和瓶身自身的光泽不是同一处。若实物是亮面，瓶身被整体改成哑光就偏离了实物，应恢复原片。

**Q: 用「不加商品」的提示词就能保证只出一件吗？**

不能。用件数清楚的实拍做基线，检查下载稿及实际版位。若无法保留实物细节和件数，应改用原片。

[参考图编辑的回退方法](reference-editing.md) · [Flare 与 Sunburst 怎么选](flare-vs-sunburst.md)

## EN Summary

When a reflection in a GPT Image 2.5 product image looks like an extra item, compare the original and the downloaded edit at the listing-card size. Use a non-mirrored photo for the main image if the item count is ambiguous. Edit only the supporting surface on Flux Art, preserve the product's authentic finish, and reject any result that adds a separate item or changes the product itself.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
