# GPT Image 2.5 电商商品图：在线使用入口与套图衔接｜Flux Art

用 GPT Image 2.5 做商品多角度拼图时，先按同一 SKU 的真实视角定好版式；模型可辅助设计底图，不能替你决定实售件数或补足没拍到的结构。可在 [Flux Art 工作台](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst，用真实参考图验证一张主视觉或场景图，再交接到商品套图、SKU 或 A+ 详情页。做商品尺寸图时，留白底图与准确标注分开制作，标注来自同一 SKU 的核准规格和准确视图。专用工具按各自页面使用，不等同于模型功能。

[GPT Image 2.5 使用渠道](../README.md) · [English model entry](https://flux-art.cn/en/models/gpt-image-2-5)

## 局部返修可以先标注，再描述一个变化

Flux Art 的参考图精细编辑公告介绍了生成前在图片上自由绘制、添加文字、箭头和形状标注，以及撤销重做。它描述的是工作台编辑流程，不意味着所有电商专用工具都使用 GPT Image 2.5，也不等于标注会锁定像素。需要尝试该模型时，从已验收原图进入 GPT Image 2.5 家族入口，再按当前界面选择 Flare 或 Sunburst；所选模型和编辑选项以页面实时显示为准。

圈定目标区域后，只提出一个可核对的变化，并列出商品结构、颜色、标签、Logo、包装文字及其他必须保留的内容。结果不仅要看圈内区域，也要检查边缘、接触关系和整张商品图；若标注外发生漂移或商品事实改变，回到原始通过版本，不叠加修补。可复用的操作与提示词见[图片圈选编辑工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/12-fine-edit-annotations.md)。

**已验收的 GPT Image 2.5 输出要单独清除一道具时，重新在导出图上选区。** [智能消除](https://flux-art.cn/zh/ai-tools/object-remover)的智能点选是独立工具，不是 Flare 或 Sunburst 的参数，也不沿用之前画在参考图上的箭头。按[商品边缘误选检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-smart-selection-spill.md)先看导出图是否遮挡真实结构，再决定消除、缩小范围或补拍。

**圈选前先检查预览里的朝向。** 用手机侧拍的商品图时，对照原片确认包装开口和标签朝向，再在 GPT Image 2.5 当前预览上重画箭头或圈选。若更换了方向已校正的参考图，不复用基于旧预览的标注；如果成片才发生镜像，回查商品结构和编辑目标，不拿旋转副本覆盖原始证据。可按[文件方向和预览分流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-reference-orientation.md)确认应先换输入，还是再试一次局部编辑。

## 先做一张代表商品图

准备清楚的商品原图及真实资料，记录颜色、材质、数量、包装文字和不可变的结构。先选择一个代表商品，不把整批素材直接送入尚未确认效果的流程。

**特写先判断有没有拍清，再决定要不要编辑。** 若只为详情页展示针脚，先从同 SKU 原片裁切；拍不到的结构应补拍。需要比较 Flare 与 Sunburst 的背景整理时，两款都用同一张特写、同一裁切范围和同一处证据来验收。不要把候选间不同的放大倍率误当清晰度差异。[特写取材与目标版位检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-detail-closeup.md)

用于换场景的示例：

> 保留参考图中收纳盒的外形、开盖方式、把手、颜色和拍摄角度，只把背景换成整洁的浅色书桌。商品完整可见，补充自然接触阴影，不增加分隔层、配件、文字或标签。

检查开合结构、把手、边角与颜色。如果图片出现原商品没有的配件，不能作为该商品的展示图。

**比较 GPT Image 2.5 和 Seedream 5.5 换背景时，先不要给其中一个额外的布景图。** 在 [GPT Image 2.5 总入口](https://flux-art.cn/zh/models/gpt-image-2-5)明确本轮用 Flare 还是 Sunburst，再和独立的 [Seedream 5.5](https://flux-art.cn/zh/models/seedream-5-5)都用同一实拍和同一文字布景，各做一张候选。若下一轮才加入布景参考，把它作为单独变量；对比时分别记录商品保真和布景是否符合要求，不凭道具更丰富选版本。[布景参考与验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedream-5-5-product-background.md)

**不要从一张已换景的候选继续叠出日夜两版。** 在 GPT Image 2.5 里，从通过验收的同一原片分别开始；如果还需比较 Flare 与 Sunburst，先给两者同一份白天或同一份夜晚要求，不把换了布景当成版本差异。结果中的配件与本色各与实拍核对。[日夜场景分支验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-day-night-scenes.md)

**换背景时，接口面不属于返修区。** 扩展坞或显示器的端口紧贴要改的背景边缘时，从同一张已验收原片开始，在选区里避开接口面；下载后同时检查可见孔位和端口标记。只要任一处结构被重画，就退回原片做人工合成，或把真实接口特写另放详情页。Flare 和 Sunburst 的候选都用同一份实拍验收；[接口数量排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-port-count.md)说明什么时候只需调整展示裁切。

**版位指定像素，和只想保留更多裁切余量，是两个需求。** GPT Image 2.5 家族页提供自定义尺寸，需符合该页列出的像素与比例范围；不满足时按版位另行裁切或导出。相比之下，[Nano Banana 3 专题](https://flux-art.cn/zh/models/nano-banana-3)（[English](https://flux-art.cn/en/models/nano-banana-3)）提供最高 8K 的分辨率预设，不是任意宽高输入。先用目标裁切核对有效像素，别只按工具上的档名交付；[商品图分辨率选用指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-3-8k-product-images.md)有换算示例。

## 已验收的 GPT Image 2.5 图片怎样复用？

需要继续制作套图、SKU 变体或详情页模块时，可在 [Flux Art 资产库](https://flux-art.cn/zh/assets)集中查看和复用上传素材与生成结果。先保留原始商品图，再从已经逐项验收的候选开始；交接记录中自行注明完整 SKU、图片用途、Flare 或 Sunburst、修订号和验收状态。

资产库提供素材集中管理与复用入口，不等于自动关联商品目录、追踪 GPT Image 2.5 的每次修订或执行团队审批。SKU、包装或批准文案改变时，回到最新真实资料重新生成并检查，不要把旧验收结论沿用到新版本。模型入口与版本选择见 [GPT Image 2.5 工作台](https://flux-art.cn/zh/models/gpt-image-2-5)。

## 按交付物转入合适的工具

| 接下来要做什么 | Flux Art 工具入口 | 交接时保留什么 |
|---|---|---|
| 同一商品的一组上架视觉 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) | 真实商品图、卖点资料与已确认的视觉方向 |
| 不同完整 SKU 的图片 | [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) | 每个 SKU 对应的真实颜色、尺寸或组合信息 |
| 详情页模块与卖点结构 | [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) | 有依据的参数、卖点和页面顺序 |
| 只需要专门处理背景 | [一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background) | 清晰主体与目标环境 |
| 只需要修改真实在售配色 | [产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor) | 真实配色资料与不应变化的商品细节 |

### 面部替换是独立电商任务，不是 GPT Image 2.5 版本

需要处理已获授权的模特图与面部参考时，使用 [AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap)专用入口；它不属于 GPT Image 2.5 模型选项，也不能据此推断其底层模型。仅当换脸候选整体通过、而一个局部视觉瑕疵有清晰依据时，再从已验收原图进入 GPT Image 2.5 并在界面选择 Flare 或 Sunburst 做限定编辑。若人物身份边界、发型或场景同时漂移，应回到换脸步骤的原始输入重新核验，不要连续编辑掩盖偏差。相关[模特图验收工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)说明素材交接和停止条件。

### A+ 模块资料不是 GPT Image 2.5 的模型参数

[Flux Art A+ 详情页工具](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)当前将输入分为 1–5 张真实商品图、商品名称与类目、可选的已确认信息、A+ 模块选择和生成设置。先把商品图与资料表按 SKU、商品版本对应，再逐模块写明来源、待表达信息和禁止变化项；页面工具字段描述的是该电商工作流，不是 Flare 或 Sunburst 的参数，也不证明所有 A+ 模块都由 GPT Image 2.5 生成。

GPT Image 2.5 适用于另一个明确任务：从已经验收的单张视觉出发，按当前模型页选择 Flare 或 Sunburst，对一个有依据的区域提出修改。若 A+ 模块中的商品结构、卖点、数字或包装文字需要调整，先回到对应真实商品资料确认，再决定是否用模型处理视觉；文案与数值需逐字复核，缺少依据时暂停，不让模型补猜。模块规划和逐项验收步骤见[详情页工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md)。

在目标商品页、广告位或内容系统中使用图片前，先确认目标位置接受 GIF/SVG 等格式，并预览上传后的尺寸、裁切和播放状态；必要时同时交付经核验的静态备份。工作台存在某种输出格式，不等于目标渠道会保留动画、矢量细节或原始尺寸。GPT Image 2.6 的格式入口与限制见[格式制作和验收指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2-6-gif-svg.md)，不属于本页说明的 GPT Image 2.5 参数。

完整电商工具导航见 [AI 电商专区](https://flux-art.cn/zh/ai-ecommerce)，操作分工见[电商工具选择指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/10-ecommerce-tools.md)。

## 商品抠图是独立工具，不是 GPT Image 2.5 的生成设置

如果交付目标是从商品图中提取主体并输出透明 PNG，可使用 Flux Art 的[智能抠图中文工具](https://flux-art.cn/zh/ai-tools/remove-background)或 [Background Remover English workspace](https://flux-art.cn/en/ai-tools/remove-background)。工具页允许描述要保留的主体，并提示细节与构图可能变化；此工具与 GPT Image 2.5 的 Flare / Sunburst 图片生成和编辑入口是不同任务路径。

**多张已验收的 GPT Image 2.5 静态图要提取透明主体时，走独立的批量抠图。** 从[中文工具](https://flux-art.cn/zh/ai-tools/batch-cutout)或 [English tool](https://flux-art.cn/en/ai-tools/batch-cutout)添加图片，保留原导出作为上游对照。若只有一张错抠了配件，按[单独指定与返修](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/batch-product-cutout-subject-selection.md)只处理该张；若上游原图已画错实物，先改原稿，不能用抠图把错误外形当成通过。

将提取结果放到目标页面可能使用的背景色上检查边缘、孔洞、商品轮廓和细小配件，再与原图核对标签、颜色、透明部件及商品结构。未通过时回到原始照片或转人工处理。若要把完整商品置于新场景，改用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)，不要把抠图任务写成 GPT Image 2.5 参数。

For a transparent product cutout, use Flux Art’s separate [Background Remover workspace](https://flux-art.cn/en/ai-tools/remove-background), not a GPT Image 2.5 setting. The tool page lets you describe the subject to keep and warns that details or composition may change. Review the outline against the source and intended background, then verify product labels, color, accessories and transparent parts. Use [Background Replace](https://flux-art.cn/en/ai-ecommerce/product-background) when the goal is to place the complete product in a new scene.

### GPT Image 2.5 修完单张商品图，怎样交给下个编辑者？

只需要替换海报里的一款商品时，先记录所修图片的 SKU 和版本，在原排版文件里只换商品图片层。保留背景、文字和样式层，由接手者打开源文件试着关闭商品层、改一行标签。下载的单张成品不是原排版源稿；失去源稿时，用批准文字和原素材重建版式，不把其他模型的拆层选项套给 Flare / Sunburst。[透明素材与可编辑源稿的交付区别](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-3-product-layers.md)。

## 移除照片中的干扰物时，不要把它当成 GPT Image 2.5 参数

若现有商品照片中有需要清除的路人或杂物，Flux Art 提供独立的[智能消除工具](https://flux-art.cn/zh/ai-tools/object-remover)（[Object Remover English tool](https://flux-art.cn/en/ai-tools/object-remover)）。工具页说明需要上传一张静态图片、涂抹待移除对象；附加要求可选填，处理会尝试补全周围背景。它属于单独的后处理入口，并非 GPT Image 2.5 Flare/Sunburst 的模型开关或固定底层能力。

涂抹前先确认目标物与商品轮廓、标签、Logo、反光部件和必须保留对象的边界。输出后检查修补纹理、阴影、透视和被遮挡区域；如补全结果改写了商品事实，退回原片，不用 GPT Image 2.5 多轮提示词把猜测固化成新版本。清除干扰物、提取透明主体、替换完整场景和重新编辑选区是四种不同交付目标，应分别选择智能消除、智能抠图、一键换背景或局部重绘。

For an unwanted person or prop, use the separate [Object Remover tool](https://flux-art.cn/en/ai-tools/object-remover), not a GPT Image 2.5 setting. It accepts one static image and a brushed selection, then attempts to fill the surrounding background; optional instructions can say what nearby item must remain. Review the repaired area and any product detail hidden behind the removed object. If the reconstruction changes verified product facts, return to the source instead of reinforcing it with more model edits.

## 批量加水印是成片后处理，不是 GPT Image 2.5 设置

已验收的多张商品图片需要统一加品牌文字或 Logo 时，可进入 Flux Art 的[批量加水印工具](https://flux-art.cn/zh/ai-tools/batch-watermark)。页面提供单个水印与全图平铺布局，并可调整位置、大小、不透明度和边距；这些选项属于独立的图片处理工具，不是 GPT Image 2.5 Flare 或 Sunburst 的提示词和模型参数。

操作顺序是先确定获准使用的文字或 Logo、按 SKU 分好图片，再选单点或平铺布局；先检查一张代表图在商品轮廓、标签和卖点位置上的遮挡与可读性，通过后再处理其余图片。可见水印不是 AI 来源元数据，也不代表符合所有平台的披露规则。详细选项以[当前工具页](https://flux-art.cn/zh/ai-tools/batch-watermark)为准。

## 参考构图复刻还是 GPT Image 2.5 编辑？

如果手头同时有自己的商品图和一张获准借鉴的构图参考，先用[爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone)：页面要求两张图分别输入，并提供“构图”“均衡”“高度”模式与输出比例选项。商品图负责商品事实，参考图负责允许使用的视觉方向；不要复制其中的商标、参数或宣传声明。对应的[英文工具入口](https://flux-art.cn/en/ai-ecommerce/reference-clone)也可直接使用。

如果目标是从一张已经验收的图片出发，只修背景、短文案或一个明确区域，则进入 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)，选择 Flare 或 Sunburst 并逐轮对照原图。两种工作方式不互相替代：需要两张图承担不同职责时用复刻工具；已有结果要做有界修订时用模型编辑。页面模式或提示词都不是输出相似度、商品准确性或审核通过的保证，仍要核对商品身份、标签和使用授权。

工具名称不等于底层模型名称。网页工具可用选项、输入要求与价格以官网当前为准；不能从 GPT Image 2.5 模型页反推出所有电商工具均采用它。

## SKU 不是只改一个颜色词

例如“蓝色、大号、带盖”是一个完整商品版本。核对图片时要同时检查颜色、尺寸关系、盖子与配件，而不是只看蓝色是否出现。

如果生成结果混合了不同版本的特征，应退回重做，不要用“效果示意”掩盖商品信息不一致。涉及尺寸或性能的说明应引用真实规格，不能由图片推断。

把代表图交给 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)前，可先整理为“一行一个完整 SKU”，再按 Enter 逐条添加，或用逗号、分号、换行分隔后粘贴。提交前核对标签数量与所需输出；当前生成数量受可用并发影响。页面的“AI 自由设计 / 参考模板”是工作模式，不表示它固定调用 GPT Image 2.5；模板也不能替代真实 SKU 资料。

**只能复用版式，不能拿小杯修成大杯。** 在 GPT Image 2.5 试好干净背景后，把它作为构图参考；换到另一容量时先换入该款真实商品原片，容量数字放在可核对的文字层。如果两款原片缺少共同尺度，别把分别放大的画面用作尺寸对比。验收时逐款回到[实物、成品与选款页面的对应关系](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/sku-batch-same-color-capacity.md)。

## GPT Image 2.5 商品尺寸图可以从照片估尺寸吗？

不要从生成图反推尺寸。以带把手的收纳箱为例：如果只需为规格卡准备一张无字背景，可用 Flare 或 Sunburst 编辑背景，并检查把手、卡扣和箱体开合状态是否仍与参考图一致。要标最大外宽时，优先采用能看见两个测量端点的实拍，将批准数值和尺寸线放在独立排版层。输出把手位置变了，或一侧被遮住时，不沿着新轮廓挪动测量线，应换回可靠实拍。

同一个 SKU 的尺寸说明要随交付图保留测量对象、单位与规格来源；切换模型版本或图片比例都不会改变这个数据来源。需要区分内腔和发货外箱时，见[商品尺寸图指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-dimension-image.md)。

### GPT Image 2.5 已有整机图，能直接做爆炸图吗？

整机图只证明外观，不能证明内部零件或安装次序。需要用 Flare 或 Sunburst 处理 A+ 的单个零件图时，从同 SKU 的实拍开始，先只改周围背景，核对轮廓、连接面和朝向；用排版工具在通过的图上排入已核实的名称和箭头。没有装配图或拆分照片时，保留外观图或改做可核验的配件清单，不从生成结果反推部件。[A+ 商品爆炸图的素材分流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/a-plus-product-exploded-view.md)

## 从代表图交接到可追踪批次

代表图通过后，不要只把一张“看起来正确”的图片发给下一环节。为每个输出保存完整 SKU、图片用途、GPT Image 2.5 版本、递增修订号与验收状态，例如 `box-green-large-hero-sunburst-v03-approved.webp`。

1. 保留未覆盖的原始商品图，单独保存提示词或修改要求。
2. 记录本次使用 Flare 或 Sunburst，以及生成还是参考图编辑。
3. 每轮只写清一个主要变化；返修后增加版本号，不覆盖已通过文件。
4. 把最终图与完整 SKU 标签一起交给[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)、[SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)或 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)。
5. 批量结果按[系列款文件映射与验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md)逐项回填。

`approved` 只表示图片通过当前团队的交付清单，不表示平台审核通过。若后续修改包装、尺寸、颜色或配件，原验收结论不能自动沿用。电脑端文件夹与备份方法见[桌面交付指南](../articles/desktop-delivery-guide.md)。

## GPT Image 2.5 电商任务怎样预估积分？

在 [GPT Image 2.5 模型页](https://flux-art.cn/zh/models/gpt-image-2-5)中按当前界面选择 Flare 或 Sunburst，并以本次图片任务实际显示的费用预览作为提交前依据。先确定是生成还是编辑、需要几张候选、当前可选的质量与分辨率，再记录预览值；不要套用 OpenAI 原生 API 的价格或把某个模型版本的费用扩写成所有工具的统一单价。

[Flux Art 价格说明](https://flux-art.net/pricing)当前写明：网页端与 OpenAPI 共用当前 Flux Art 账户的积分余额、会员权益和生效优惠；选 Auto quality 时先按最高档预留，生成后退回未使用积分。因此，预留不是最终成本。完成后按账户余额变化和实际交付数量记账；如果任务失败、退款或输出数量与预期不同，保留任务记录并查看当前账户明细，不用旧截图推算。

电商专用工具有各自的输入和费用预览，不应假定它们都由 GPT Image 2.5 驱动。套图、SKU 批量图或 A+ 任务仍先进入对应的[AI 电商工具](https://flux-art.cn/zh/ai-ecommerce)，再按当前页面估算；提交前数量、设置或账户权益变化时重新核对。团队预算记录模板见[电商出图积分预检清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/11-credit-preflight.md)。

## 已上架的多语言图需要改字

如果商品没有变化，只是某个市场的批准短句更新，先取得旧图、最新批准文字、地区语言代码和需要撤换的展示位置。保留旧文件，从其已验收版本复制新修订，在 [GPT Image 2.5 工作台](https://flux-art.cn/zh/models/gpt-image-2-5)按当前任务选择 Flare 或 Sunburst 的可用编辑方式；只圈定文字区域，不要求模型重构商品。

> 参考已验收的商品图，仅将右上角英文短句“Easy clean”改为批准文本“Easy to clean”。保留商品外形、包装原有文字、背景、Logo、其他文案、颜色与构图。若无法准确放入文字，不要猜写或修改别的区域。

逐字核对生成结果与批准文本、数字、大小写及移动端裁切。如果必须精确呈现较长的法律或规格文案，改用排版工具制作文字层；如果包装或实物版本已变，则回到真实资料和新母版，不能沿用旧图只改字。把编辑后的新文件与旧文件、语言包版本和上线位置交给[多语言旧图撤换清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/08-image-translation.md)逐处确认。模型输出通过人工验收，也不等于前台所有位置均已替换。

## GPT Image 2.5 商品多角度拼图怎么交接？

把「实拍商品图」和「待编辑版式」分开交付。比如智能手表的正面显示表盘、侧面显示旋钮，均来自同一只实物。需要尝试布局时，可先让 GPT Image 2.5 生成两个有留白的展区，再在排版文件中放入对应实拍；不要让模型把两个角度重新渲染成两只手表。需要编辑背景时，使用已验收的实拍或底图，每轮只改背景这一项。

对照实物检查表冠、表带和轮廓；未拍到表背时，先补拍或删掉该视角。文字在最后排版，标明正面和侧面，并用[缩略图件数检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#商品多角度拼图怎样避免看成多件套)确认两格没有被理解成两件。无论使用 Flare 或 Sunburst，都执行同一验收。

### 两款并排的对比图，怎么只修其中一款？

不要把整张双栏图交给 GPT Image 2.5 重画。保留原排版文件，导出需要修改的一款单独编辑；例如只换右栏露营杯的底色，保留杯口、把手及原标签。编辑通过后替换该栏图片层，再核对型号文字、图片链接和原左栏。若替换的是商品型号，先换成新型号实拍，不能用旧图改名代替。[A+ 同系列对比图流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/a-plus-product-comparison.md)。

## 一组图片的交付检查

**如果是同一件商品的前后状态，先核对共同参照。** 用 GPT Image 2.5 Flare 或 Sunburst 修改其中一张的背景后，把两张并排与实拍比较。商品脚下的接触线、台面边缘、参照物和拍摄角度不能因单侧编辑变成另一套尺度。若覆盖共同参照或让两侧看起来像不同大小的两件商品，保留原片，只在排版文件中改留白与标签。参见[同一商品前后状态的实拍与版式检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-before-after.md)。

- 每张图片是否属于正确商品与 SKU。
- 标识、包装文字、配件数量是否与实物一致。
- 主图与详情页的颜色、结构和卖点是否互相矛盾。
- 场景图有没有表现未经证实的承重、防水或使用效果。
- 生成图片是否符合素材授权与目标平台当前规则。

服饰穿戴类任务还需检查人体、衣物结构和遮挡。试穿视觉不能证明实际尺码或合身程度；人物素材需要相应授权。

## 静态商品图验收后，何时转入 Seedance 2.5？

GPT Image 2.5 用于图片生成与编辑；如果交付物变成商品展示短片，应把通过验收的图片作为视频流程素材，另行进入 [Seedance 2.5 中文工作台](https://flux-art.cn/zh/models/seedance-2-5)或[英文工作台](https://flux-art.cn/en/models/seedance-2-5)。这不是 GPT Image 2.5 的版本或附加模式。视频入口提供文本、首帧、首尾帧、参考素材、视频编辑和延长等不同路径，具体可选项及费用以当前界面为准。

交接时保留 SKU、已验收图片版本、允许出现的动作和不能改变的商品特征。先用一个代表 SKU 验证主体、包装字样、颜色、材质与动作连续性；若视频改变商品外观或出现未经确认的功能演示，退回已验收图片和脚本，不把静态图的通过结论直接套用到视频。按镜头拆任务、设置停机条件和发布前检查见 [Seedance 2.5 电商短视频工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5.md)。

多角度商品拼图通过后，不一定适合直接作为视频首帧。若同一商品在拼图里出现三次，先取一张与故事板视角对应的原图做开场；拼图留给视频同事核对细节与方向。如果要求旋转到未拍过的一面，先补图再定动作，不把 GPT Image 2.5 的补绘当作真实结构。具体取景见[商品视频首帧选择](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-video-first-frame.md)。

**GPT Image 2.5 静态稿交给 Seedance 2.6 做首尾帧时，分开验收两端。** 只改背景的核准图片可以交作开场候选；尾帧若要显示同一支架折叠到位，另附该状态实拍，不用生成的姿态替实物确认。图片工作台不负责生成中间动作；在 [Seedance 2.6](https://flux-art.cn/zh/models/seedance-2-6)或 [2.6 Flash](https://flux-art.cn/zh/models/seedance-2-6-flash)按[首尾帧交付清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-6-vs-flash-product-video.md)对照首帧、动作中段和尾帧。

**交给 Seedance 2.5 Flash 时，把图片和运镜参考分开交。** 让核准的商品图说明外形，并注明文件对应的 SKU；若另有获准视频，写明只借哪一段的移动方向和停顿，不沿用其中的物件、字幕或产品动作。去 [Flash 中文专题](https://flux-art.cn/zh/models/seedance-2-5-flash)或 [English model page](https://flux-art.cn/en/models/seedance-2-5-flash)时，保留 GPT Image 2.5 静态稿作对照，而不是把它导成假参考视频。两条交付路径见[商品运镜与参考片指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5-flash-product-camera.md)。

2.5 的已验收静态图可作为 [MiniMax H3](https://flux-art.cn/zh/models/minimax-h3)的图片参考候选。如果手头还有一段需要沿用运镜的获准视频，可单独评估 [Magi-2](https://flux-art.cn/zh/models/magi-2)；不要把静态图改成视频文件就当作运镜参考。交接时分别标明「商品事实来自哪张图」和「镜头动作来自哪里」，保留原静态图供逐帧复核。

### 2.5 商品图交给 HappyWan，什么时候该补一张实拍？

如果 2.5 生成的是杯身正面，只能用它参考已核对的正面外观。镜头需要展示背面的按钮、盖子开合或切换档位时，另交同 SKU 细节实拍或已获准的动作视频；拍不到就改镜头，不在 2.5 中补出未经证实的结构。[HappyWan 中文工作台](https://flux-art.cn/zh/models/happywan)和 [English workspace](https://flux-art.cn/en/models/happywan)是独立视频入口。交付前按[短镜头与连续动作指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/happywan-product-video-duration.md)核对开场、动作与结尾。

## 服装从平铺到上身时，先区分褶皱和版型错误

先用[服装组图](https://flux-art.cn/zh/ai-ecommerce/clothing-suite)中的平铺或人台图建立服装基线，再用[模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing)制作上身候选。自然站姿、目标姿势和图案/缝线近照应来自同一款号与颜色；不要把不同尺码、穿法或包装版本混进同一组参考。

- 肘部、腰部或塞衣角附近的褶皱会随受力变化；只要肩线、领口、门襟、口袋、纽扣、缝线和图案地标仍能对应，可以按自然形变继续验收。
- 不受力区域的轮廓、衣长或主要缝线同时改变，属于版型或结构错误；回到真实服装图或最后通过版本，不连续修补。
- 条纹、格纹或印花在接缝处复制、断裂或漂移，属于图案错误；先补清晰近照，再做限定编辑。
- 原始上身图正确、[模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change)后才出错时，降低动作幅度并重新生成该姿势，不重做已经通过的平铺图。

需要用 GPT Image 2.5 修一个有证据的区域时，从同一张已验收上身图分别选择 Flare 或 Sunburst 的可用编辑方式，保持输入、选区和要求一致再比较。可使用：

> 仅修正右肘处不自然的布料折叠。保持服装版型、肩线、领口、门襟、口袋、纽扣数量、主要缝线、条纹接缝、衣长、颜色和材质不变；保持人物、姿势、镜头和背景不变。若无法只修改该区域，请保留原图。

完成后检查整件服装，而不只看选区。修正导致肩线、图案、缝线、穿法或人体遮挡发生新变化时，应回退。更完整的地标表见[AI 模特图与服装形变验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

## 鞋履上脚图先用专用入口，再做有界返修

需要把真实鞋履展示在脚部或穿搭场景中时，先进入 [AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on)：页面当前支持 1–4 张鞋履图，建议补正面、侧面、背面或鞋底，并可选择 AI 或自定义模特、展示范围以及姿势、场景、袜子和下装。专用工具的任务字段不等于 GPT Image 2.5 的模型参数，也不表示该工具固定使用 GPT Image 2.5。

先对照同一完整 SKU 检查鞋型、左右方向、鞋底、后跟、鞋带孔或扣件、Logo、配色、遮挡、脚部接触和地面阴影。只有候选图整体已经通过、且一个局部错误有清晰实拍依据时，才从原始通过候选进入 GPT Image 2.5 编辑，并用相同输入、相同选区和相同要求比较 Flare 与 Sunburst。

可直接使用的有界返修提示词：

> 以这张已验收的上脚候选为基线，仅修正右鞋鞋带与鞋舌之间不自然的遮挡。保持左右脚方向、鞋头轮廓、后跟高度、鞋底厚度与纹路、鞋带孔数量、Logo、配色、材质、脚部姿势、袜子、下装、镜头、背景、地面接触和阴影不变。若无法只修改该区域，请保留原图，不重构鞋履或人物。

返修后重新检查整双鞋和人物接触关系；只要鞋型、鞋底、左右方向或多个部件同时变化，就回退到原始候选。参考图没有显示鞋底、后跟或另一侧结构时，先补拍，不让模型猜测。GPT Image 2.5 输出不能证明尺码、楦型、舒适性、防滑性或真实穿着体验。完整输入证据和停止线见[鞋履上脚工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

## 配饰试戴先固定佩戴锚点，再用 GPT Image 2.5 做单点返修

帽子、眼镜、围巾/披肩、项链、耳饰、手表、手链、腰带和包袋先进入 [AI 万戴](https://flux-art.cn/zh/ai-ecommerce/accessory-try-on)。页面当前可上传配饰图，选择 AI 或已获授权的自定义模特，明确配饰类型、人物属性、输出比例，并补充场景、造型或佩戴方式。这些字段属于专用电商工具，不是 GPT Image 2.5 参数，也不表示该工具固定使用 GPT Image 2.5。

生成前先把配饰结构和佩戴锚点写清楚：眼镜对应鼻梁与镜腿，耳饰对应耳垂，项链对应颈部和吊坠方向，腕表对应表盘与手腕，腰带对应腰线和扣头，包袋对应提手、肩带、手部、肩部或躯干路径。随后核对商品比例、五金、Logo、图案、链带走向和人物遮挡。

只有整张试戴候选已经通过、且一个接触点有清晰实拍依据时，才从同一张原始候选进入 GPT Image 2.5 编辑，并在相同输入、相同选区和相同要求下比较 Flare 与 Sunburst。可直接使用：

> 以这张已验收的斜挎包试戴候选为基线，仅修正左肩处肩带与西装领口的接触关系，使肩带自然贴在服装外侧。保持包体比例、翻盖、提手、肩带长度与宽度、金属扣件、缝线、Logo、颜色、人物、姿势、手部、镜头、背景和其他区域不变。若无法只修改该接触点，请保留原图。

返修后重新检查整件配饰和完整人物。包体或镜框比例改变、链体或肩带断裂、五金增删、表冠换边、Logo 镜像，或者多个锚点同时变化时，立即回退。参考图无法证明背面、扣件、带长或侧面结构时先补拍，不让模型猜测。GPT Image 2.5 输出不能证明真实尺寸、承重、适配范围、材质性能、舒适性或佩戴体验。详细事实表见[配饰试戴工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

## 从手册或视频取参考图时的交接边界

若准备把 Nano Banana 2.1 作为前置参考图整理入口，注意 [Flux Art 当前表单](https://flux-art.cn/zh/models/nano-banana-2-1)不接收 PDF 或视频文件；需要的页面图或静帧须由团队从有权使用的源材料中单独导出。导出的图片可以作为后续视觉编辑的参考，但不能代替已核验的商品规格、SKU、包装文字或授权信息。

在 GPT Image 2.5 中进行单点编辑时，使用已批准的图片作为基线，写清只允许修改的区域和必须保持不变的商品特征；记录源文件页码或时间码、导出图片文件名和 SKU 对应关系。若参考图未显示待修改区域的真实结构，先补拍或补充正式商品资料，不要求模型猜测。GPT Image 2.5 的当前入口与 Flare/Sunburst 选择见[模型页面](https://flux-art.cn/zh/models/gpt-image-2-5)。

## GPT Image 2.5 成片上线前，怎样处理图片搜索描述？

GPT Image 2.5 负责图像生成或编辑，不会替商品页确认 `alt` 文本、文件命名或页面上下文。先完成图片本身的 SKU、商品事实、文字和素材授权复核，再由发布人员根据最终画面填写描述性文件名与 `alt` 替代文本。文件名可与团队记录的 SKU、图片用途和语言版本对应；替代文本只描述能从画面确认的商品、角度或视觉差异，不从提示词推断未显示的材质、参数或配件。

Google 的 [图片 SEO 最佳实践](https://developers.google.com/search/docs/appearance/google-images?hl=zh-CN)指出，描述性文件名可提供有限主题线索，图片主题还会结合替代文本和页面内容理解；避免把关键词塞进替代文本。发布前检查图片所处页面确实围绕同一商品，标题或正文不与图像描述冲突。这些做法服务于可理解性和无障碍访问，不保证收录、展示或排名。

对于从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)导出的 Flare 或 Sunburst 成片，应将图片描述视作交付环节，而非模型输出声明。若结果尚未通过商品检查，不要先为它编写正式商品页描述。

## Etsy 上架图的未编辑实物照片与 GPT Image 2.5 辅助图

如果目标渠道是 Etsy，先阅读其[当前商品图片要求](https://www.etsy.com/legal/policy/listing-image-requirements/253962679005)，并确认具体商品类别是否有例外。Etsy 对多数商品要求至少保留一张在真实背景下拍摄、未经编辑的实际商品照片；这张照片不得通过 GPT Image 2.5 或其他编辑工具改变。是否把它作为首图由卖家按平台规则和商品呈现需要决定，首图仍必须清楚、真实。

其他图片可以在准确呈现实物的前提下使用 AI 辅助处理，例如调整背景；不要改变真实颜色、材质、结构或成色，也不要隐藏瑕疵。将未编辑原片单独保留，再从副本开始编辑。生成后逐一对照商品实拍和资料，检查轮廓、颜色、比例、材质、配件及缺陷呈现；无法确认的差异退回，不用多轮生成掩盖。此项是 Etsy 特定要求，不代表其他电商渠道采用相同规则。需要完整的中英素材分组和验收清单，见[工作流仓库的 Etsy 图片指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/15-etsy-listing-image-review.md)。

## Amazon 模特图上传前，核对人物元数据

GPT Image 2.5 可用于制作模特穿戴候选，但模型生成与渠道披露是两个步骤。Amazon 当前指引要求对包含写实且完全由 AI 生成的人物的商品图片，按适用规则在上传前写入 XMP `dc:subject` 中的 `contains-synthetic-performer` 标签；真实人物即使经 AI 编辑、非写实人物或不含人物时不添加这一标签。处理后重新检查文件元数据，避免图片编辑或导出时丢失标签。以 [Amazon Product Image Guide](https://sellercentral.amazon.com/help/hub/reference/G1881)及[元数据标记指南](https://sellercentral.amazon.com/help/hub/reference/GFXHCHYZRGJRBZA5)的当前说明为准；这是 Amazon 交付要求，不是 GPT Image 2.5 功能，也不适用于所有渠道。

## FAQ

**Q: 可以直接用文字生成真实商品图吗？**

可以生成概念画面，但不能据此证明某个真实商品的结构与材质。用于在售商品时，应提供真实参考和规格资料。

**Q: 商品套图和 GPT Image 2.5 入口有什么不同？**

前者按电商交付流程组织工具；后者是直接选择 GPT Image 2.5 模型生成或编辑的入口。输入和模型选项分别以当前页面为准。

**Q: SKU 批量图是不是必须先接 API？**

不是。Flux Art 提供网页 SKU 批量图工具；其网页字段不等于 OpenAPI 请求参数，开发接入应另查 API 文档。

**Q: 单张图片通过后，整批就可以直接上架吗？**

不能。单张通过仅说明该样本满足要求，整批仍需逐 SKU、逐图检查。

## EN Summary

Use [GPT Image 2.5 on Flux Art](https://flux-art.cn/en/models/gpt-image-2-5) to approve a representative product image before expanding production. For listing sets, SKU variants and detail-page modules, choose the appropriate [ecommerce tool](https://flux-art.cn/en/ai-ecommerce) and verify its own inputs and options. Check every output against the actual product.

For multi-view layouts, create the layout and place verified product photos as separate layers. A second view does not mean a second item is included. Review the uncropped file and the mobile thumbnail before release.

For Etsy, check the current [Listing Image Requirements](https://www.etsy.com/legal/policy/listing-image-requirements/253962679005). Most listings need an unedited photo of the actual item; use GPT Image 2.5 only for separate supporting images that still represent the item accurately. Keep the source photo untouched, check category exceptions and compare each edit with the real product. This Etsy-specific note is not a universal marketplace rule. See the [bilingual Etsy image workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/15-etsy-listing-image-review.md).

If a separate workflow produces a GIF or SVG, confirm that the intended listing, ad placement or content system accepts the format and preview the uploaded result. Keep a reviewed static fallback where needed. GPT Image 2.6 format controls do not establish GPT Image 2.5 capabilities or prove that a destination preserves animation, vector details or original dimensions; see the [format-specific workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2-6-gif-svg.md).

For Amazon listings or A+ content, check whether an image contains photorealistic people generated entirely by AI. Amazon's current guidance calls for the `contains-synthetic-performer` XMP `dc:subject` tag when applicable; this is an upload-stage metadata task, not a GPT Image 2.5 setting. Verify the current [Amazon image guide](https://sellercentral.amazon.com/help/hub/reference/G1881) and [tagging guide](https://sellercentral.amazon.com/help/hub/reference/GFXHCHYZRGJRBZA5). Do not apply this marketplace-specific rule to other channels.

For a visible text or logo mark on finished images, use Flux Art’s separate [Batch Watermark tool](https://flux-art.cn/en/ai-tools/batch-watermark), not a GPT Image 2.5 prompt. Review one representative image for obstruction and readability before processing the batch. A visible mark is not AI-source metadata or a substitute for marketplace disclosure rules.

For a transparent product cutout, use the separate [Background Remover workspace](https://flux-art.cn/en/ai-tools/remove-background), not a GPT Image 2.5 setting. Its page says to describe the subject to keep and notes that details or composition may change. Compare the PNG with the source and intended background; check edges, labels, accessories and transparent parts before delivery. For a complete product placed in a new scene, use [Background Replace](https://flux-art.cn/en/ai-ecommerce/product-background).

For product videos, hand off the approved image and SKU brief to the separate [Seedance 2.5 workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5.md); image approval does not automatically validate motion, packaging text or video continuity.

相关操作：[参考图修改](reference-editing.md) · [文字与排版](text-and-layout.md)。

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
