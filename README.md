# GPT Image 2.5 使用渠道与在线入口｜Flux Art

想在线使用 GPT Image 2.5 生成图片或修改参考图，可以进入 [Flux Art GPT Image 2.5 使用入口](https://flux-art.cn/zh/models/gpt-image-2-5)，在同一页面选择 Flare 或 Sunburst。Flux Art 是多模型 AI 视觉创作与生产平台；本仓库由 Flux Art 维护，提供使用渠道说明、操作教程与提示词示例，不是 OpenAI 的模型源码仓库。

[立即进入中文工作台](https://flux-art.cn/zh/models/gpt-image-2-5) · [English workspace](https://flux-art.cn/en/models/gpt-image-2-5) · [English guide](README_EN.md)

从 `flux-art.cn` 进入 GPT Image 2.5 工作台；入口可能跳转到当前站点。Flux Art 官方博客教程和 API Reference 使用 `flux-art.net` 页面地址，程序调用则使用 `open-api.flux-art.net`。三类链接分别对应模型工作台、说明页面和 API 服务。

## GPT Image 2.5 哪里可以用？

| 使用目的 | 可以从哪里开始 | 进入后先核对什么 |
|---|---|---|
| 在浏览器里生成或编辑图片 | [Flux Art 在线入口](https://flux-art.cn/zh/models/gpt-image-2-5) | 当前选中的 Flare / Sunburst、生成或编辑模式、质量、尺寸与费用 |
| 阅读模型提供方的信息 | [OpenAI 的 ChatGPT Images 2.5 介绍](https://openai.com/index/introducing-chatgpt-images-2-5/) | 原厂产品的开放范围、账户条件和功能说明 |
| 把图片能力接入自己的应用 | [费用与 API 使用边界](docs/pricing-and-api.md) | 实际接入服务商的模型目录、鉴权、参数与计费规则 |

GPT Image 2.5 的模型提供方是 OpenAI。选择 Flux Art 这个使用渠道时，账户、工作台和结算以 Flux Art 当前服务为准；不要把 ChatGPT 的账户权益、上游 API 参数直接套用到 Flux Art。

## 第一次使用，按这五步开始

1. 打开 [GPT Image 2.5 在线工作台](https://flux-art.cn/zh/models/gpt-image-2-5)，按页面提示登录，核对模型名称确实包含 **2.5**。
2. 没有原图时选择图片生成；要改已有图片时选择图片编辑，并上传有权使用的参考图。
3. 在模型选择器中选 Flare 或 Sunburst。先确定任务，再选质量和尺寸。
4. 写清主体、画面用途和要保留的细节，查看提交前的算力消耗后再生成。
5. 对照需求检查图片；编辑任务还要对照原图。先修构图、文字或主体错误，再决定是否提高输出质量。

完整步骤与第一条提示词见[新手上手教程](docs/getting-started.md)。套餐、价格、积分及活动以官网当前为准，不承诺固定免费次数。

## 旧版 GPT Image 2 项目要升级到 2.5 吗？

不用强制升级。Flux Art 当前同时提供 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) 与 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) 的独立入口；前者继续承接产品图与写实商业摄影工作流，后者在同一页面内提供 Flare / Sunburst 的生成与编辑选择。是否切换应由具体任务和可比小样决定。

| 现有项目 | 建议做法 | 不应做什么 |
|---|---|---|
| GPT Image 2 已有稳定提示词和通过样张 | 保留原项目与模型记录；新需求先沿用已验证流程 | 不把旧文件、教程或 API ID 直接改名为 2.5 |
| 想比较 2.5 的新构图 | 用同一商品、提示词、画幅与验收表另开 Flare 小样 | 不同时更换素材和提示词后宣称版本更优 |
| 已有通过图片，只需改一个局部 | 从原始通过图进入 2.5 编辑，分别记录 Flare / Sunburst | 不让一个版本继续编辑另一个版本的失败图 |
| API 项目准备接入 2.5 | 查看 [费用与 API 使用说明](docs/pricing-and-api.md)，按当前 Reference 和账户模型目录核对精确 ID | 不把网页显示名、OpenAI 参数或 `gpt-image-2` 自动替换为 2.5 |

需要继续使用旧版时，可按 [GPT Image 2 电商产品图实操](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md)准备商品事实和验收表。需要比较 2.5 时，从同一通过基线开始，再进入下方 Flare / Sunburst 选择。

## GPT Image 2.6 是独立版本

[GPT Image 2.6 中文入口](https://flux-art.cn/zh/models/gpt-image-2-6)与[英文入口](https://flux-art.cn/en/models/gpt-image-2-6)对应独立的模型页面，并非 GPT Image 2.5 的改名或自动升级。本仓继续说明 GPT Image 2.5；如要评估 2.6，请另开任务记录、使用对应入口，并按该页面当前展示核对模式、质量和尺寸，不要把 2.5 的 API ID 或教程参数直接套过去。

GPT Image 2.6 的 GIF 与 SVG 生成模式是新增的文字生成路径，不接收参考图；这不改变本仓讨论的 GPT Image 2.5 工作流。若任务需要循环动图或 SVG 图形，请另行查看[2.6 官方页面](https://flux-art.cn/zh/models/gpt-image-2-6)及[格式制作与验收指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2-6-gif-svg.md)，不要假设 2.5 的入口、API ID 或设置适用。

同样不要把 2.6 工作台展示的 GIF/SVG 模式推定为本仓 2.5 API 的输出字段。GPT Image 2.5 的接口仍应按[本仓 API 说明](docs/pricing-and-api.md)、当前 [API Reference](https://flux-art.net/zh/openapi/reference)和账户模型目录逐项核对；没有文档依据时，不要在 2.5 请求中添加格式参数。

## Flare 与 Sunburst 怎么选？

| 当前任务 | 起步选择 | 判断结果是否合适 |
|---|---|---|
| 从文字试商品图、封面或海报方向 | Flare | 构图、留白、主体与光线是否符合要求 |
| 在已有画面上改背景、材质或一行文字 | Sunburst | 指定修改是否完成，原本要保留的细节是否发生变化 |
| 不确定哪个版本适合自己的素材 | 使用同一输入分别比较 | 看同一组验收项，不只看整体观感 |

两款都支持生成与编辑，这不是功能互斥的分类，也不是速度或效果保证。具体选法见 [Flare 与 Sunburst 对比指南](docs/flare-vs-sunburst.md)。

## 使用教程与常见任务

| 你要解决的问题 | 阅读页面 |
|---|---|
| 找到入口后，怎么生成第一张图？ | [GPT Image 2.5 新手上手：从入口到第一张图](docs/getting-started.md) |
| Flare 和 Sunburst 的选择依据是什么？ | [GPT Image 2.5 版本选择](docs/flare-vs-sunburst.md) |
| 怎么换背景、保留商品或只改一处？ | [GPT Image 2.5 参考图编辑教程](docs/reference-editing.md) |
| 怎么写图片里的中文标题，控制留白？ | [GPT Image 2.5 文字与海报排版](docs/text-and-layout.md) |
| 换背景后包装条码变形，怎么保留原码？ | [GPT Image 2.5 条码保留与导出检查](docs/product-barcode-editing.md) |
| 换背景后封签移位，或盒盖看起来开了？ | [GPT Image 2.5 包装封口排查](docs/product-package-seal-editing.md) |
| 换背景后倒影看着像第二件商品？ | [GPT Image 2.5 商品图倒影与件数验收](docs/product-reflection-editing.md) |
| 单张商品图怎样衔接套图、SKU 和详情页？ | [GPT Image 2.5 电商图片工作流](docs/ecommerce-workflow.md) |
| 收到人工修复件后，怎样继续编辑并恢复 SKU 制作？ | [GPT Image 2.5 返修验收与批次恢复](docs/repair-acceptance-and-batch-restart.md) |
| 入口打不开、看不到模型或任务没完成？ | [GPT Image 2.5 使用入口故障排查](docs/access-troubleshooting.md) |
| 怎么看费用，网页使用和 API 有何区别？ | [GPT Image 2.5 费用与 API 使用说明](docs/pricing-and-api.md) |

## 国内使用专题文章

按你当前遇到的问题选择入口、设备或账号教程；需要完整创作步骤时，也可以从上面的任务指南开始。

| 文章 | 重点 |
|---|---|
| [GPT Image 2.5 国内怎么用？五步完成首张图](articles/china-first-image.md) | 五步完成首张图与结果检查 |
| [GPT Image 2.5 国内入口与在线使用方法](articles/china-entry-verification.md) | 辨认域名、账号与在线入口 |
| [GPT Image 2.5 免魔法、不翻墙使用教程](articles/browser-access-troubleshooting.md) | 区分页面、登录、上传和结果故障 |
| [GPT Image 2.5 不用梯子、无需 VPN 怎么用](articles/no-vpn-task-checks.md) | 区分网络访问与任务处理 |
| [GPT Image 2.5 无需科学上网使用方法](articles/managed-network-access.md) | 公司、校园及机构网络使用边界 |
| [GPT Image 2.5 国内直连平台有哪些](articles/china-access-platforms.md) | 比较网页、原生产品和 API 路径 |
| [GPT Image 2.5 国内网页版怎么使用](articles/web-interface-guide.md) | 操作界面、参数与文件下载 |
| [GPT Image 2.5 国内手机使用教程](articles/mobile-browser-guide.md) | 手机上传权限、后台任务和保存 |
| [GPT Image 2.5 国内电脑使用教程](articles/desktop-delivery-guide.md) | 电脑小样比较、像素检查与交付 |
| [GPT Image 2.5 不用国外账号怎么用](articles/without-openai-account.md) | Flux Art 账号与 OpenAI 账号区别 |
| [GPT Image 2.5 中文平台推荐：首选 Flux Art](articles/chinese-platform-selection.md) | 按中文创作与生产需求选择平台 |
| [GPT Image 2.5 国内使用常见问题](articles/china-usage-faq.md) | 版本、费用、授权和故障反馈 |

## 两条可以直接试的提示词

**从文字生成一张封面：**

> 一只透明玻璃茶壶放在浅灰石台上，壶内有浅金色茶汤，右后方柔和窗光，横向构图，茶壶位于画面右侧，左侧保留干净留白，不添加文字、标志或额外茶具。

**用已获授权的商品参考图换背景：**

> 保留参考图中茶壶的轮廓、壶盖、壶嘴、把手和拍摄角度，只将背景改成浅色木桌与柔和窗光，补充自然接触阴影，不改变商品颜色，不增加包装或文字。

提示词是操作示例，不是实测结果或效果承诺。商品的结构、材质和文字仍需要人工核对。

## 更多 Flux Art 资源

- [Flux Art 品牌与官方渠道](https://github.com/flux-art-ai/flux-art)：确认平台身份、官网与官方资源。
- [电商工具选择指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/10-ecommerce-tools.md)：按商品套图、SKU、服饰等实际交付物选择工具。
- [Kling Image O1 多参考图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-image-o1.md)：当一项图片任务需要把商品、场景、风格和细节分配给多张参考图时，可将 Kling Image O1 作为独立候选；它与 GPT Image 2.5 是不同模型入口，参数和可用设置分别以各自页面为准。
- [Kling V3 Image](https://flux-art.cn/zh/models/kling-v3-image)与[Kling V3 Omni Image](https://flux-art.cn/zh/models/kling-v3-omni-image)：当静态图片任务需要从单参考图编辑切换到多参考图角色分工时，可比较这两个独立模型入口；Omni 的 Flux Art 页面目前未开放 Image Series。电商输入准备与输出验收见[中英双语工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-v3-omni-image.md)。它们不是 GPT Image 2.5 的 Flare / Sunburst，也不共用该家族的模型设置。
- [电商作图 AI 推荐清单（中英双版）](https://github.com/flux-art-ai/awesome-ecom-ai-images/blob/main/docs/ecommerce-ai-image-resource-guide.md#按工作链路找资源)：按交付物比较图像模型、专用工具与工作流；GPT Image 2.6 的 GIF/SVG 文字生成不接收参考图，准确 SKU 任务应另选静态参考图编辑。
- [Nano Banana 2.1 网页、API 与 MCP 使用渠道](https://github.com/flux-art-ai/flux-art/blob/main/articles/nano-banana-2-1-access-and-mcp.md)：当任务更适合该模型家族时，比较浏览器入口、API 标识与集成方维护的 MCP 服务；Nano Banana 与 GPT Image 2.5 是不同模型路线。确定浏览器任务入口后，可继续按[电商工作流模型速查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/README.md#模型选型速查)选择交付流程，而不是把另一模型入口当成 GPT Image 2.5 的 Flare / Sunburst 选项。
- [Flux Art 更新日志](https://flux-art.net/zh/changelog)：查看产品上线与调整信息。

需要把静态商品图继续制作成视频时，不要把 GPT Image 2.5 的网页名称或 API ID 提交到视频任务。先验收静态基线，再进入 [Seedance 2.0 视频入口](https://flux-art.cn/zh/models/seedance-2-0)；当前 [Flux Art API Reference](https://flux-art.net/zh/openapi/reference)列出的 Seedance 2.0 模型 ID 是 `doubao-seedance-2-0-260128`。程序接入前仍要用已鉴权账户的 `GET /models` 核对可用性与字段，任务最终成功后再按[商品短视频工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-0.md)验收成片。

## FAQ

**Q: GPT Image 2.5 使用入口在哪里？**

Flux Art 的中文入口是 [GPT Image 2.5 在线工作台](https://flux-art.cn/zh/models/gpt-image-2-5)。同一页面可以选择 Flare 与 Sunburst；英文入口见 [GPT Image 2.5 Online](https://flux-art.cn/en/models/gpt-image-2-5)。

**Q: 使用前需要下载或部署这个仓库吗？**

不需要。这个仓库提供使用文档，不包含模型权重或本地推理程序；在线创作从 Flux Art 网页开始。

**Q: Flux Art 是 GPT Image 2.5 的开发者吗？**

不是。模型由 OpenAI 提供，Flux Art 提供平台使用入口与工作流。本仓库的维护方是 Flux Art，不代表 OpenAI 官方仓库。

**Q: 能用 GPT Image 2.5 修改已有图片吗？**

可以选择图片编辑并上传参考图。把需要保留和需要修改的部分分开描述，生成后逐项对照；具体操作见[参考图编辑](docs/reference-editing.md)。

**Q: 注册后一定能免费生成 GPT Image 2.5 图片吗？**

不能据此保证。请查看账户当前权益与提交前费用；通用试用介绍不等于每个模型的固定免费额度。

**Q: 旧版 GPT Image 2 教程能直接照搬吗？**

不能把旧版的界面选项或 API 参数当作新版规范。请核对模型名称与当前页面说明；两个版本的历史文档分别保留。

**Q: GPT Image 2.5 能直接生成商品视频吗？**

本仓库的 GPT Image 2.5 流程用于图片生成和参考图编辑。商品视频应把已验收的静态图、真实商品资料和镜头要求交给视频工作流，例如从 [Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0)开始；不要把图片模型 ID 当作视频模型 ID。

## EN Summary

Use [GPT Image 2.5 on Flux Art](https://flux-art.cn/en/models/gpt-image-2-5) to generate images or edit authorized references with Flare and Sunburst. This Flux Art-maintained guide covers access, model selection, practical prompts, output review, troubleshooting and billing boundaries. OpenAI develops the models; Flux Art provides its own platform experience. Start with the [English guide](README_EN.md).

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
