# GPT Image 2.5 参考图编辑教程：换背景与局部修改｜Flux Art

做 GPT Image 2.5 参考图编辑时，从 [Flux Art 在线工作台](https://flux-art.cn/zh/models/gpt-image-2-5)选择图片编辑，上传有权使用的参考图，并分别写清“保留什么”和“改什么”。主图和详情页配件不一致时，先确认两份图片属于同一 SKU；挂错图不需要重新生成。商品图上传后颜色不一样但母版仍与实物相符时，先查交付副本。透明商品换背景时，瓶内透景也要核对；标签、瓶盖和液面不属于背景，原材质无法分辨时先补拍。

[使用入口总览](../README.md) · [English workspace](https://flux-art.cn/en/models/gpt-image-2-5)

## 先选一张能说明问题的原图

原图应让关键部位清楚可见。模糊的标签、被遮挡的结构或看不清的材质，不能靠提示词补成真实商品事实。涉及人物时，确认肖像及素材使用权限；不要用换脸结果冒充真实代言。

如果任务需要多份素材，应先明确各自用途，并遵守当前界面支持的上传数量与格式。本指南不把其他模型的参考图上限套用到 GPT Image 2.5。

## 什么时候应先用模特专用工具？

GPT Image 2.5 适合对已通过主体做有界编辑，但“服装上身、只换姿势、只换面部”已有更明确的任务入口。先按输入分流，再决定是否需要局部返修：

| 当前输入和目标 | 先用哪个入口 | GPT Image 2.5 的安全角色 |
|---|---|---|
| 服装商品图需要生成模特穿戴候选 | [模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing) · [EN](https://flux-art.cn/en/ai-ecommerce/model-wearing) | 整体候选通过后，仅修一个有实物证据的褶皱、边缘或接触点 |
| 已有模特图，只改变姿势 | [模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change) · [EN](https://flux-art.cn/en/ai-ecommerce/model-pose-change) | 姿势、人物、服装和场景均通过后，仅修一个局部异常 |
| 已有模特图和已获授权的面部参考 | [AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap) · [EN](https://flux-art.cn/en/ai-ecommerce/model-face-swap) | 授权、面部边界、光线、发型、姿势和场景通过后，仅处理一个可指认区域 |

不要用 GPT Image 2.5 在错误的模特图上连续叠加修补。若服装结构、人物身份、姿势或多个区域同时错误，应回到对应专用工具和原始输入；这些工具的名称也不代表其底层使用 GPT Image 2.5。多步验收见 [Flux Art 英文模特图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/en/09-model-photo.md)。

## 场景一：只换背景

适合已经认可商品形态，只想换拍摄环境的情况。

> 保留参考图中香水瓶的瓶身轮廓、瓶盖、标签、颜色和拍摄角度，只将背景改为浅米色石材台面与柔和侧光。保持瓶身完整，添加自然接触阴影，不修改标签，不增加花朵或其他瓶子。

验收时依次看：

- 瓶盖、瓶肩、瓶底和透视有没有变形。
- 标签字样、位置与比例有没有变化。
- 台面接触是否自然，有没有漂浮感。
- 反光是否合理，商品颜色是否被环境光严重改变。

出现主体错误时，回到原图重试更小的修改，不沿用错误结果。

### 只换背景却混入参考图中的另一件商品

用 GPT Image 2.5 参考图编辑给香水瓶换背景时，若场景参考里也有一个瓶子，先回到原始商品图。只要浅石台和左侧窗光，就试一次仅用原始商品图加文字的编辑；确实要借场景的取景和空间关系，再换一张不含另一只瓶子的场景参考。需要比较 Flare 与 Sunburst 时，两次使用同一套干净素材，别同时换模型和参考图。

结果如出现第二只瓶子、原瓶盖变形或标签成为别款，先退回该候选，不在已经混入其他商品的图上盖字或描边。比较干净素材和原稿里的瓶肩、瓶盖、标签与接触阴影，通过后再扩展其他背景。更多输入处理见[场景参考图的裁切与选用](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md#场景参考图里有另一件商品怎么办)。

### 透明玻璃换背景，变化应到哪里为止？

如果清玻璃香水瓶的背景要从木桌换为浅石台面，可以从瓶头、标签和透明区都清楚的实拍出发。把修改约束写成「只将木桌换为浅石台面；玻璃透明区呈现新环境，保持瓶口、厚底、标签、瓶盖、液体颜色与液面不变」。先试一张候选，和同一张原图并排；若需比较 Flare 与 Sunburst，保持原图、目标台面与验收标准相同。

瓶外换好而瓶内仍透出木纹，先用[透景、瓶边和标签的验收表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md#透明商品换背景后瓶身还看得到旧背景怎么办)找出原片可保留的信息。若标签变形、液面移动或透明变成磨砂，退回原图或补拍；不要用后续编辑遮住错误。最终按实际投放背景验收，不能用浅底的通过结论替代深底验收。

深底候选新增一条横向高光时，不要立刻圈选抹掉：先以原片的瓶肩和标签为固定参照，看液体边界是否移动。比较 Flare 和 Sunburst 时，两张候选都用同一张直立、同机位的实拍做基线。若只有反光改变而实物仍清楚，无需返修液面；不能分辨时先补拍。[液面与反光的对照检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-fill-level.md)

### 怎样只改包外背景，不重画内袋？

在 GPT Image 2.5 试做之前，用同款开口实拍确认拉链与包口边缘，再用近照定位内袋；把可编辑区域写成「包外桌面」，避免笼统要求「让照片更明亮」。如果同一张图里深色内衬和背景连成一片，可先用原片裁切或手工排版；把内袋抹亮并不能证明那里有隔层。比较 Flare 和 Sunburst 时固定同一开口原片和修改边界，逐项核对内袋位置、数量和开口方向。[包包内衬与内袋验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-bag-lining.md)

### 窗内是商品，不是要换掉的背景

用 GPT Image 2.5 编辑有透明窗的零售盒时，如果实拍已看清窗膜、内托和商品，提示词可写「只替换盒外台面；盒身、透明窗和窗内实物不动」。比较 Flare 与 Sunburst 时，两版都从同一张正面原片开始。若浅色台面渗进窗里，或内托颜色随布景改变，不要在错误候选上加第二轮修补；回到原片做蒙版合成。原片反光已盖住内容时，就先补拍。[开窗后可见区域的检查方法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-windowed-packaging.md)

## 场景二：只改一种材质

概念设计可以尝试材质变化；真实在售商品图必须以实际材质为准，不把概念效果当作商品实拍。

> 保持参考图椅子的轮廓、结构、位置、拍摄角度和背景不变，只将座面改为深棕色皮革。保留座面的边界与自然缝线，不改变椅腿和椅背材质。

重点检查材质是否溢出到其他部位、边缘是否改变，以及原有接缝或结构是否被重画。商业图片不能通过精修掩盖影响购买判断的真实成色与缺陷。

### 只换了背景，为什么领口附近的细条纹也变了？

用 GPT Image 2.5 参考图编辑时，把下载稿与同一张原片按相同倍率对齐，先看条纹经过领口、门襟或口袋边时是否错位。如果偏差只在下载稿出现，不要用这份稿继续修改领口。比较 Flare 与 Sunburst 时应各用同一张原片，只要求改背景；两份候选都重画了花型，就保留原片中的商品，用蒙版换背景。若差异只在店铺缩略图出现，先查页面加载尺寸。[原片、编辑稿和缩略图对照](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-photo-moire.md)

## 场景三：只替换一行标题

> 保留参考海报的配色、插画、装饰和版式，只把主标题改成“秋日花房”。保持标题原有位置和视觉大小，不增加副标题或其他文字。

结果需逐字校对，包括标点、空格和多余字。标题正确但其他区域发生变化时，应视为未完成原任务。复杂文案可改用排版工具处理，见[文字与排版指南](text-and-layout.md)。

## 多轮编辑怎样避免越改越偏？

每轮保存原图、提示词与选中版本，命名时区分原始素材和已验收结果。一次只推进一个变化，例如先换背景，再改标题；每一步都通过后再继续。

如果连续修改使商品结构逐渐偏离，停止使用当前结果，回到最后一张验收通过的图片。不要用更长的提示词同时修复多个已经累积的错误。

## 换背景后商品变了，应该重试还是换模型？

先定位变化范围，再决定下一步。背景好看但瓶口、标签或配件变了，仍不是合格的商品编辑结果；提高质量或尺寸也不能证明这些事实已经恢复。

| 看到的问题 | 先检查什么 | 下一步怎么处理 |
|---|---|---|
| 瓶盖、杯柄、接口等结构改变 | 原图里该部位是否清楚，提示词是否混入改变角度或外形的要求 | 回到原图，只保留换背景任务；缺少可见结构证据时补真实照片 |
| 标签字样变了，但主体轮廓正常 | 标签是否在源图中可读，是否同时要求改文案、材质或光线 | 减少同时变化的项目；关键包装字仍错误时采用保留原商品区域的合成或人工修图 |
| 商品浮在桌面上 | 接触点、阴影方向、透视是否矛盾 | 从最近合格版本单独调整环境与接触阴影，再检查商品本身 |
| 一轮比一轮更不像原物 | 是否把带有错误的上一张结果继续当参考 | 回到原图或最后一张通过验收的图，停止在错误版本上叠加修改 |

在 [Flux Art GPT Image 2.5 工作台](https://flux-art.cn/zh/models/gpt-image-2-5)切换 Flare 与 Sunburst 时，用同一原图、同一修改要求和可比设置重新开始，不把已经漂移的图片交给另一个版本接着改。保留项始终不通过时，应缩小生成式修改范围，而不是无限重试。

需要比较其他路径时，可使用 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)并按[多图融合与系列款检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/nano-banana-2.md)核对参考素材；已有 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) 工作流也可作为相同商品资料下的对照。这里不预设哪款模型一定胜出。

只想完成单项商品换景，还可以进入[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)。这是按任务组织的工具入口，不代表它使用 GPT Image 2.5；需要整套图片时再看[商品图与套图衔接](ecommerce-workflow.md)。

## 渠道退回后，还要继续用 GPT Image 2.5 吗？

只有退回原因位于生成或编辑结果本身时，才需要回到模型。把退回图与已验收母版、渠道当前要求并排查看，可以避免在正确母版上做多余改动。

| 退回原因 | 是否回到 GPT Image 2.5 | 下一步 |
|---|---|---|
| 商品结构、材质、包装文字或指定保留区域错误 | 是 | 回到真实原图或最近通过版本，在 [GPT Image 2.5 使用入口](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst，一次只修一个目标；完成后重新检查所有保留项 |
| 母版正确，仅渠道文件裁切、压缩、格式或尺寸错误 | 否 | 保留母版，只重新导出衍生文件，并按[合规与渠道交付清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)复核 |
| 渠道规格、活动文案或交付范围变更 | 视修改内容而定 | 建立新版本并记录需求来源；需要一整套商品素材时进入[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)，多 SKU 任务进入 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) |

不要覆盖原母版或已退回文件。保留退回原因和修正结果，才能在下一轮确认问题已经消失且没有新增商品事实错误。

同一个经过 GPT Image 2.5 编辑并验收的母版派生横版和竖版时，记录两份交付各自来自哪个母版版本。如果只修复了其中一份的裁切，另一份可保持不变；若修改的是母版上共用的包装字或配件，两份交付都要重新对照实物。见[横竖图交付与页面核验](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-image-responsive-handoff.md)。

## GPT Image 2.5 连续编辑失败后怎样回退？

同一个已核实要求在连续、可比的 Flare 或 Sunburst 复测中仍失败，或每次修改都会破坏另一处已验收内容时，停止沿用当前结果。模型选择不是继续叠加错误版本的理由。

| 证据 | 决策 | 记录与交接 |
|---|---|---|
| 最后通过版本保持商品结构、颜色和文字正确 | 回退母版 | 保存该母版、失败结果、唯一修改项和复核结论；从母版重新开始一次局部编辑 |
| 原图不能清楚证明标签、材质、接口或完整商品版本 | 重建输入 | 补真实照片、包装稿或 SKU 资料；没有证据时不让 GPT Image 2.5 猜测商品事实 |
| 精确包装字、Logo 或关键结构在可比复测中仍无法可靠保留 | 缩小生成范围或转人工 | 交给排版、修图或合规人员处理，并附原图、通过母版、准确文字和差异位置 |
| 商品母版正确，问题只存在于渠道裁切、压缩、格式或尺寸 | 不再调用模型 | 从正确母版重新导出，并按[渠道交付清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)复核 |

如果需要在 Flare 与 Sunburst 之间重新比较，应使用同一原图、同一修改目标和可比设置，各自从已通过版本开始。把“回退原因、重建了哪些资料、是否转人工”写入任务记录，避免失败图被误当作下一轮素材。

## 上线后发现与实物不符，怎样做限定修正？

先保存问题文件、线上位置、完整 SKU、反馈指出的差异和当前截图，并停止把该文件继续用于批量或新渠道。取得能证明正确商品事实的实物照片、包装稿、色卡或规格资料；只有“用户说不一样”但没有可辨认依据时，先补资料，不让 GPT Image 2.5 自行判断真实版本。

从原图或最后通过版本开始，在 [Flux Art GPT Image 2.5 使用入口](https://flux-art.cn/zh/models/gpt-image-2-5)选择当前可用的 Flare 或 Sunburst 编辑方式，一次只修一个已确认差异。例如：

> 参考实物照片，仅将商品正面的旋钮数量修正为两个，并保持外壳轮廓、材质、颜色、Logo、包装文字、背景、阴影和构图不变。不要添加参考资料中不存在的按键、接口或配件。

修正后并排检查真实依据、旧图和新图：争议点是否正确，未要求变化的结构、颜色、文字和配件是否仍一致。通过后再按[上线反馈处置清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)替换商品页、缩略图、详情模块及其他受影响位置。若差异来自渠道裁切或压缩，保留母版并重新导出，不需要回到 GPT Image 2.5；若多次可比编辑仍破坏正确区域，回退并转人工修图。

## 原图没拍到背面、接口或包装小字，还能继续编辑吗？

只有编辑结果不会展示缺失信息时才能继续。例如，清理已知正面的背景可以继续；要求补出未拍摄背面、重画看不清的接口或生成不可读的包装小字时，应先暂停并补真实资料。

| 任务 | 继续条件 | 必须暂停的情况 |
|---|---|---|
| 只换背景 | 已知商品轮廓和可见区域清楚，目标角度不新增结构 | 新场景会露出没有参考的背面、底部或侧面 |
| 修正接口或按键 | 有同一 SKU 的清晰近照，能核对数量、形状和位置 | 原图模糊、被遮挡或不同版本资料互相冲突 |
| 修正包装文字 | 有批准文本或可读包装稿，并明确限定文字区域 | 型号、数字、单位或警示语无法辨认 |
| 添加包装与配件 | 有当前装箱清单及逐件照片 | 配件数量、版本或是否随箱不明确 |

补齐资料后，从原图或最后通过版本重新开始，一次只处理一个已证实目标。例如：

> 参考接口近照，仅修正商品右侧接口为一个 USB-C 接口和一个圆形电源口；保持商品正面、外壳轮廓、颜色、材质、Logo、背景、光影和构图不变。不要生成参考图中没有的接口、按键或文字。

完成后把输出与[补拍清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md)逐项对照。若模型仍改动正确区域，缩小生成范围或转人工修图，不用多次重试代替商品证据。

### 图里多出一个配件，适合局部编辑吗？

若买家选的是单品，页面却加载了真实套装图，按[主图和详情页配件核对流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#主图和详情页配件不一致怎么排查)更正素材绑定，不用 GPT Image 2.5 去改正确的套装图。若是已确认的单品图多出道具，且道具与商品、随附物均不重叠，可基于清晰实拍考虑一次限定编辑：只移除道具，保留商品边缘、随附物与包装文字。若多余物件挡住主体或与必要配件重叠，优先找无遮挡原片或补拍，不让模型补猜后面的结构。

## 商品颜色偏了，GPT Image 2.5 应该校色还是换色？

先确认差异的来源。把同一件实物、批准色卡、完整 SKU 和中性光线下的参考照片并排查看；若原图受混合光或自动白平衡影响，目标是校正拍摄色偏，不是创造新配色。若目标是另一种真实在售颜色，则需要该 SKU 的实物与批准颜色依据。

拍摄色偏已经被可靠基线确认时，可从原图或最后通过版本开始一次限定编辑：

> 仅校正照片因拍摄白平衡造成的偏蓝，使商品颜色与同光线下的批准色卡一致。保持商品轮廓、材质纹理、高光、Logo、标签文字、背景、阴影和构图不变；不要生成新的颜色版本。

若已验收母版只在某一块屏幕上偏色，先检查该设备的显示模式、亮度和色彩配置，不要让 GPT Image 2.5 为单一显示器重画正确母版。实物、色卡或包装资料互相冲突时也应暂停，不能用 Flare 或 Sunburst 的结果决定真实商品颜色。

真实 SKU 换色可进入[产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor)，但应为目标 SKU 准备实物图、批准色卡与明确映射；该工具按任务组织，不代表它使用 GPT Image 2.5。无论走哪条路径，输出后都要重新检查材质高光、包装文字、Logo、阴影和未要求变化的区域。完整判断表见[商品颜色排错流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

### 加了场景参考才偏色，先改哪个变量？

留在同一个 GPT Image 2.5 版本，用同一张基准商品照和同一条换背景提示词。把疑似引入色偏的场景参考拿掉，保留其他设置，做一张对照。若去掉场景图后商品恢复正常，只用文字交代光照，或改用无同类商品的空场景图；若两张仍偏色，检查基准图与光线要求，不急着切换 Flare / Sunburst。反光材质上确实存在的环境色，应结合实物资料判断，不要把所有高光视为错误。

### 上传后才变色，还要换 Flare 或 Sunburst 吗？

母版在色彩管理查看环境中仍与批准色卡一致，就不必切换 Flare / Sunburst，也不用写补偿色偏的提示词。先按[上传色差排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md#商品图上传后颜色不一样怎么排查)检查上传副本与页面图片。如果母版已经偏离源参考，才回到编辑前的正确版本；先核对同一光线下的实物和参考图，再限定一个修改目标。只在页面上看见偏差，不能证明模型改错了商品颜色。

## 商品比例不对时，能用 GPT Image 2.5 修透视吗？

可以处理已经确认属于拍摄透视的有限问题，但不能用生成结果决定商品真实尺寸。开始前准备同一完整 SKU 的正视图、侧视图、真实尺寸表，以及与商品处在同一平面的尺度参照；若这些资料互相冲突，应先暂停并重拍。

先判断问题来源：

- 正视图和尺寸表一致，只有近距离斜拍出现前大后小，优先重拍或调整机位，再考虑有限编辑。
- 多个角度都显示同一部件过长、过短或位置错误，应按结构错误处理，回到真实原图或最后通过版本。
- 缺少尺寸来源、正视基线或可靠尺度参照时，不要求 Flare 或 Sunburst 猜测“正确比例”。

确认只是拍摄透视后，可从原图开始一次单变量编辑：

> 仅修正拍摄造成的透视变形，使商品正面边线与正视参考一致。保持真实长宽比例、接口数量与位置、Logo、标签文字、颜色、材质、背景和阴影不变；不要拉长、压扁或新增商品结构。

分别使用 Flare 或 Sunburst 时，保持原图、提示词和可比设置一致，不让一个版本接着修改另一个版本的失败图。验收时把结果与正视图、侧视图和尺寸表并排，在相同显示尺度下检查轮廓、部件位置、文字与未修改区域。若修正透视同时改变了真实比例、接口或包装信息，立即回退；需要整体重建时可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)，完整诊断表见[商品图透视与比例排错](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

## GPT Image 2.5 能修玻璃、金属商品的高光吗？

可以尝试处理已经确认属于局部光影的有界问题，但不能用编辑结果判断商品真实材质。开始前准备同一完整 SKU 的原始未裁切文件、材质说明、稳定光线下的实物照片和最后通过版本；玻璃、金属、亮漆或透明包装缺少这些依据时，应先补拍。

先区分三种情况：

- 商品轮廓、纹理、透明度和多角度对照都正确，只有一处高光过硬、断裂或遮挡标签，适合尝试一次有界编辑。
- 窗户、摄影棚或周围物体映在商品表面，并且换机位后反射随之移动，应先调整拍摄环境，不把真实环境反射当作材质错误。
- 金属像塑料、玻璃变浑浊，或多个角度的纹理与反射关系都不可信，应回到真实素材；需要重建写实产品图可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)。

证据表明只需修一处高光时，可从原图或最后通过版本开始：

> 仅柔化商品右上方已标出的硬高光，使其与提供的稳定光线参考一致。保持真实材质纹理、透明度、商品轮廓、接缝、标签文字、Logo、颜色、背景和阴影不变；不要改变其他反射区域，不要把金属改成塑料或把透明材质改成不透明。

分别选择 Flare 和 Sunburst 时，应使用同一原图、同一提示词与可比设置，并各自从通过版本开始。检查整张图而不只看修正区域：若高光改善但表面纹理、颜色、透明关系、边缘或文字发生变化，立即回退。需要更完整的证据表与停止条件，可查[亮面商品高光与材质排错](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

## 换成白底后丢了白色商品边缘，还能用 GPT Image 2.5 补吗？

取决于原图是否看得清。若白色耳机实拍中的头梁曲线、耳罩接缝和耳罩之间的空隙都清晰，可回到这张未处理原图重新做一次有界编辑。不要上传已经丢边的结果让模型猜原样。可把需求写成：

> 只把商品后面的背景换为白色。保留原图中的头梁曲线、耳罩接缝以及两耳罩之间的空隙，保持耳机颜色、纹理和标识不变。不要填满空隙，不给轮廓加描边。

把本次结果与原图并排，在同一倍率检查接缝和空隙。若再次切掉真实部分，回到原图做手工选区与合成；原图本身没有可信边缘就补拍。若下载图的结构与轮廓完整、只在商品卡片预览里变淡，先查展示环节，不必换 Flare 或 Sunburst 重跑。[白底成品排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/01-white-background.md)。

## FAQ

**Q: 参考图编辑一定要选 Sunburst 吗？**

不一定。Sunburst 偏向精细编辑，Flare 也能编辑。可按[版本选择指南](flare-vs-sunburst.md)做同条件比较。

**Q: 能把一张模糊商品图变成准确高清图吗？**

清晰度提高不等于真实细节恢复。无法辨认的标签或结构应补充真实资料，不能采用模型猜出的商品信息。

**Q: 提示词写“只改背景”就足够了吗？**

还应写出重要保留项，并在结果中检查。“只改”说明任务边界，但不保证结果自动满足边界。

**Q: 编辑结果出错后应该继续用它修吗？**

如果错误涉及需要保持的主体，优先回到原图或最近通过验收的版本；继续沿用错误图可能累积偏差。

## EN Summary

Use [GPT Image 2.5 reference editing on Flux Art](https://flux-art.cn/en/models/gpt-image-2-5) with authorized, readable source images. Separate preserved details from the intended change, inspect both, and return to the last accepted image if revisions drift. If a standalone item shows the bundle's image, fix the SKU-to-image assignment first. If an extra prop obscures part of the product, use an unobstructed photo rather than guessing the hidden structure.

When replacing the backdrop behind clear glass, compare the view through it with the intended scene. Reject changes to the label, fill level or material; if the old scene cannot be separated from the product in the source, take a new photo.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
