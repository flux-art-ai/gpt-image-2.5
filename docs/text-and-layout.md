# GPT Image 2.5 中文文字与海报排版：使用入口和提示词｜Flux Art

在 [Flux Art 的 GPT Image 2.5 在线工作台](https://flux-art.cn/zh/models/gpt-image-2-5)制作商品图时，如果遇到包装文字镜像，先跟同视角实拍比对商品结构，别把局部错字当成整图反向。若只是小字模糊，先打开下载图：文件已有坏字，用准确信息重排；文件清楚，再检查导出或页面展示。短标题可以尝试生成；密集参数、价格说明和长段正文更适合用排版工具制作，并逐字校对。

[全部使用教程](../README.md) · [English workspace](https://flux-art.cn/en/models/gpt-image-2-5)

## 将图片需求拆成四层

| 内容层 | 需要说清什么 | 示例 |
|---|---|---|
| 主画面 | 主体与环境 | 鲜花、纸袋、浅绿色背景 |
| 布局 | 主体位置与留白 | 主体放下半部，顶部留标题区 |
| 文字 | 精确到字的文案 | 标题为“周末花房” |
| 排除项 | 不要增加的内容 | 不增加日期、价格、品牌标志 |

不要只写“加点中文”“做成电商风”。这类描述没有给出可核对的文本，也没有告诉模型文字应该出现在哪里。

## 示例一：短标题海报

> 竖版花店海报，白色小花与牛皮纸包装自然摆放在下半部，奶油白与浅绿色配色，上方居中写准确标题“周末花房”，标题下方留白，整体简洁。只出现这四个汉字，不增加日期、价格、英文或品牌标志。

生成后同时核对文字与画面，不要因为花卉效果满意就忽略错字。检查标题是否有重复字、缺字、异形字或无关的小字。

## 示例二：先做无字底图

> 横向茶具宣传底图，透明玻璃茶壶放在画面右侧的浅色石台上，柔和窗光，左侧三分之一保持干净浅色留白。无任何文字、数字、图标或品牌标志。

把实际活动文案放入排版工具，更适合有多段文字、必填声明或精确对齐要求的任务。对外价格与活动内容应来自实际业务资料，不让模型自行编造。

## 示例三：替换已有海报标题

如果已有授权海报且版式满意，可选择图片编辑：

> 保留参考图的插画、背景颜色、装饰位置和整体版式，只将主标题改为“秋日茶会”。标题位置与视觉大小保持一致，不改变其他文字，不增加新内容。

这类任务可尝试 Sunburst，也可以用 Flare 作同条件比较。具体步骤见[参考图编辑教程](reference-editing.md)。

## 包装文字的两段式处理

商品包装通常同时包含视觉元素和必须准确的业务文字。先把两者分开处理，可以避免为了修一个字反复改变商品外观。

第一步，建立包装文字表。把商品名称、型号、容量、单位、警示语和必须保留的标点逐项抄录，注明来源图片或已批准文案；看不清、被遮挡或存在冲突的字段先暂停，不让模型猜测。

第二步，只编辑需要修改的区域，并明确其他内容保持不变。例如：

> 保留参考图中的瓶身形状、瓶盖、标签尺寸、背景和光线，只修改标签标题区域。标题准确写为“山野清泉”，不增加英文、容量、价格或其他小字。

| 出现的问题 | 下一步 |
|---|---|
| 个别字错误，但商品和版式正确 | 选中最小文字区域进行一次局部修改，再逐字校对 |
| 数字或单位错误 | 回到包装文字表确认完整字段，把数值与单位一起修改 |
| 反复修改仍有错字 | 生成无字或留白版本，在排版工具中放入最终文字 |
| 改字时商品结构被改变 | 停止继续扩改，回到原始参考图并缩小编辑范围 |
| 多个 SKU 的包装互相混淆 | 每次只使用一个完整 SKU 的图片和文字表；批量交付可进入 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) |

需要同时制作详情页模块时，可配合 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)或[详情页商品资料表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md)。模型负责生成或编辑视觉，最终包装文字仍以真实商品资料和已批准文案为准。

## 活动结束后移除过期文案

活动日期、价格和优惠条件到期后，不要让模型猜测“现在应该换成什么”。先根据活动排期确认需要撤下的渠道，再从已经验收的无促销母版恢复；如果没有可用母版，才对当前图片做限定区域编辑。

> 以上传图片为基础，只编辑顶部活动文字区域，移除“限时特惠”和日期。该区域恢复为与周围一致的纯色背景。商品、包装、Logo、其他文字、构图、光线和阴影保持不变。不新增价格、折扣、日期或宣传语。

编辑后按以下顺序检查：

1. 放大确认选区边缘、纹理和留白自然，画面没有残留字符。
2. 对照常规母版和真实商品资料，复核商品、包装文字、Logo 与未编辑区域。
3. 检查商品首图、裁切图、缩略图、详情模块和多语言版本，不能只替换一个文件。
4. 在目标渠道查看前台实际展示；若旧促销图仍出现，检查发布状态和渠道缓存。
5. 保存恢复文件、操作时间、渠道截图和复核结论，将过期活动版移出当前模板与交付目录。

需要重建一套常规商品图时，可使用[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)组织交付；完整排期与恢复记录见[促销主图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/02-promo-main-image.md)。GPT Image 2.5 负责图片生成或编辑，不会自动判断活动结束时间、更新电商渠道或清除缓存。

## 从无字母版制作多语言商品图

多语言商品图先从一张已验收的无字常规母版开始。母版只保留商品、包装、构图、光线、背景和清楚的文字安全区；中文、英文或其他地区版本各自复制一份，不用某个语言成品继续覆盖下一个语言。

先为目标市场建立语言包：批准文案、固定术语、品牌名、型号、数字、单位、法定文字和不可翻译项都要逐项列出来源。然后一次只处理一种语言，并限定文字区域。例如：

> 以上传的无字商品母版为基础，只在左侧留白区加入英文标题“Ready for the Weekend”。保持商品、包装、Logo、背景、构图、光线和阴影不变。不增加价格、日期、规格或其他文字。标题最多两行，不能遮挡商品。

完成后按版本关系验收：

1. 对照批准文案逐字检查拼写、标点、数字、单位和不可翻译项。
2. 检查断行、字号层级、文字溢出和移动端裁切，不能只看大图。
3. 对照无字母版检查商品、包装、Logo、构图和未编辑区域是否变化。
4. 在文件名或清单中记录完整 SKU、语言/地区、来源母版、实际版本、渠道和复核人。
5. 每个语言和渠道版本独立通过；一个版本正确不代表其他版本也正确。

需要建立术语表、不可翻译项和渠道文件映射时，使用[图片翻译与多语言套图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/08-image-translation.md)。密集参数、长段说明或必须精确对齐的法定文字仍应放入排版工具；GPT Image 2.5 不替代翻译、法律或渠道审核。

### 英文商品图本地化的三种交付路径

英文并不等于把中文逐字换成英文。先由目标语言审核人批准市场文案，再按文字量和版式要求选择路径：

| 交付要求 | GPT Image 2.5 的边界 | 交付记录 |
|---|---|---|
| 一个短标题或单个文字框 | 只编辑已定义区域；Flare 与 Sunburst 如需比较，使用同一母版与同一文案 | 母版、语言包版本、实际选择、整图复核结果 |
| 规格表、长段正文、法定文字或精确字距 | 保留无字母版，转排版工具逐字放置，不用模型概括或补写 | 批准文案、排版文件、目标语言审核人、导出版本 |
| 文案不变，仅渠道裁切或格式变化 | 不重新生成；从已验收的英文成品导出渠道衍生文件 | 渠道、图片用途、裁切/格式依据、前台截图 |

完整英文步骤见 [Flux Art AI product image localization workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/en/08-image-localization.md)。任何路径都要重新核对商品、包装、Logo、数字、单位、不可翻译项和实际前台；一个英文版本正确不能证明其他市场版本正确。

## 手机端标题被截断，要不要重新生成海报？

先打开下载的图片，再把它与手机页面截图并排看。以标题「陶瓷随行杯」为例：原图已少了「随」字，是文案本身错误；原图五字齐全，页面边缘切掉「杯」字，则是展示问题，两种情况不要用同一轮重绘来解决。

| 看到的差异 | 下一步 |
|---|---|
| 下载图里的字就错了 | 回到无字底图，把批准的五字作为独立文字层排入；若尝试 Sunburst 限定改字，完成后同时核对标题和杯身商标。 |
| 下载图正确，只有竖版裁掉末字 | 在实际竖版画框内重排标题，或使用页面自己的标题栏。调整后同时预览桌面和手机，不在原图里补写第二个「杯」。 |
| 字没被裁，页面按钮压住标题 | 在页面预览中暂时隐藏按钮以确认遮挡来源，再调整版块位置或另排文字。不要为移动页面按钮而重新生成商品。 |

### GPT Image 2.5 的方图改横幅，要重新生成标题吗？

如果商品和标题已经通过，只是横幅少了留白，先用已审无字底图做[智能扩图](https://flux-art.cn/zh/ai-tools/outpaint)（[English](https://flux-art.cn/en/ai-tools/outpaint)），检查边缘和商品后，再在排版工具放回原来那条标题。扩图是独立工作台，不是 Flare 或 Sunburst 的新画幅参数。若手里只有带字定稿且不能改字，直接用原图合成横幅，省去重新逐字校对生成标题的风险。具体分流见[方形商品图改横幅](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-banner-outpaint.md)。

### Logo 字对了，但压纹变成平面印刷怎么办？

先按商品工艺错误处理，不按标题错字处理：把通过的实拍与 GPT Image 2.5 候选对齐，看看压纹是否仍嵌在同一块皮革里，还是被替换成一层填色文字。若改图目标只是标题或背景，保留原片上的商品标记区域；不要用 Flare 或 Sunburst 反复重画它。需要补证时先拍侧光近照，再按[商品压印验收清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-embossed-logo.md)检查凹凸和位置。

## 发布前的文字检查

1. 对照原始文案逐字读一遍，不只看缩略图。
2. 放大检查字形、标点、数字、单位和可能新增的小字。
3. 用最终展示尺寸查看标题是否可读，移动端是否被裁切。
4. 检查画面里的商品与文案是否匹配。
5. 对多语言版本分别校对，不能把中文正确视为其他语言也正确。

提高质量或尺寸不等于消除文字错误。模型质量选项、价格及活动以官网当前为准。

## 下载图里小字发虚，GPT Image 2.5 还值得重跑吗？

先在同一个局部区分「字写错了」和「字正确但不清楚」。例如，已批准的单位是 `mL`，下载图写成另一个单位，属于内容错误；若下载图原字清楚，只在渠道导出后变成一团，则保留生成母图，从排版母版重做那个版位，不必把文件交回 Flare 或 Sunburst。

- **文案是后加的规格说明**：保留商品画面，用排版工具放入批准文本；缩到实际展示宽度复查同一行。必要时让必读规格使用页面文字。
- **文字印在真实包装上**：优先采用清晰的标签实拍或经批准的包装素材；参考图看不清时不要让模型猜。只有已确认原文、并且需要改的是独立的短标题时，才考虑小范围编辑，然后再次核对商品和其他文字。

可对照[详情图母版、上传件和页面的排查方法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#商品详情图小字模糊是原稿导出还是页面问题)，判断该找排版同事还是店铺维护方。

## 包装文字镜像，还是只有标题方向错了？

- **印在商品上的字反了**：以带正确标签的真实素材替换错误画面，别只凭知道文案就重绘真实包装。比如耳机盒的充电接口方向没变，但盒身型号反了，应找同款、同侧的照片；没有清楚原片就先补拍。
- **另加的短标题反了**：在排版源文件只改标题；画面和商品不需要重做。若原文件是扁平图且有干净底图，从干净底图重排，再检查未修改区域。
- **标签与不对称部件都反了**：先按[整图镜像排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md#商品主图左右翻转了怎么修)确定方向，用确定性的翻转或重新导出，不把 Flare 与 Sunburst 的比较当作修正手段。

只有确实需要重新做构图或改视觉元素时，才从最后一版有正确包装的素材开始编辑；保留同一 SKU 的原片，以便确认新图没改动其他商品细节。

## FAQ

**Q: GPT Image 2.5 能保证中文完全正确吗？**

不能保证每次正确。短标题也需要逐字核对，关键业务信息应由人工确认。

**Q: 文案越长，提示词越详细就越可靠吗？**

长文案增加逐字校对和布局调整的负担。可以让模型完成底图，把正文、表格或多段说明放到排版工具处理。

**Q: 应该先生成图片还是先写文案？**

先确认真实文案与展示版位，再决定直接生成短标题，还是保留空间后期排版。

**Q: 海报要用哪个版本？**

创意起稿可从 Flare 开始；对已有海报作小范围文字修改可试 Sunburst。选择依据见[版本对比](flare-vs-sunburst.md)。

## EN Summary

Create short text-bearing visuals through [GPT Image 2.5 on Flux Art](https://flux-art.cn/en/models/gpt-image-2-5) using exact copy and explicit placement. Proofread every output, use a separate layout tool for dense or required text, and use clear real-world label imagery for packaging details. If small print blurs only after export or on the storefront, keep the approved visual and fix the affected export or display.

For mirrored text, identify whether it is printed on the product or added as an overlay. Restore the verified packaging photo for a wrong physical label; correct only the text layer for a wrong overlay. Check the product's orientation before flipping the image.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
