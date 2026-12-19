---
name: kling-ai
description: 在 DeepSeek Harness 中为 Kling AI 编写图像提示词、视频分镜和音频提示词，准备或提交图像、视频（含可灵 4.5 Preview 与 480p 草稿转 1080p 成片）及音频生成与编辑，处理已有任务、素材上传、主体库、动作库、音色库、额度与账号连接。仅分析已有媒体且无需 Kling 时不使用。
---

# Kling AI for DeepSeek Harness

使用本包 `cordis.patch.yml` 配置的国内服务 `https://klingai.com/mcp/plugin`，工具前缀为 `mcp__Plugin-DeepSeek-kling-ai__`。浏览器 OAuth 由本机 `mcp-remote` 处理，不索取 API Key、不覆盖客户端注册信息，不在日志中保存凭证、私有账号字段或签名 URL。

## 按请求加载规则

新创作目标（含只写提示词或分镜）先按[工作流路由](references/workflow-routing.md)选择流程。明确直通时保留原词和已确认设置，跳过目录。续做沿用原流程及版本。只有当前连接完整声明提供 `skill_catalog` 时才查目录，发现或读取失败时暂停。远程包接管创作后停用下方本地创作指南和默认选型。所有流程都保留实时能力、授权、计费和结果检查。

- 先区分本轮要交付的是创作文本、待确认的生成设置、已授权的生成，还是已有任务的结果。只写提示词或分镜时直接交付创作内容，无需查询账号或上传。只准备最终设置时查询实时能力，给出方案后等待用户确认。
- 每次收费生成前列出模型、提示词、数量和相关规格（如视频时长、分辨率、画幅，或音频模式、音色和编辑来源），说明会消耗灵感值并等待用户确认。
- **图片生成提交前先查余额。** 调用 `text_to_image` 或 `image_to_image` 前，必须先调用同一连接的 `query_membership_and_credits`。未查到本轮余额、余额非正数或明确不足时，本轮不调用生成工具。暂停时按[恢复生成](references/tool-workflows.md#积分不足后的恢复)保留原任务。
- 图片提示词、图片生成、编辑、海报与参考图创作使用[图像生成 Skill](../kling-ai-generate-image/SKILL.md)。图生图复用仍有效的原素材 URL，`inputType` 使用工具 Schema 的字面值，声明 `URL` 时使用大写 `URL`。
- 视频提示词、分镜、缺少必需素材时的下一步、视频生成、480p 草稿转 1080p 成片（`draft_to_final_video`）、视频修改（`omni_ref_video`）及选型使用[视频生成 Skill](../kling-ai-generate-video/SKILL.md)。用户未指定视频模型且无远程 `skill_catalog` 工作流时：只要实时 `who_am_i.availableModels` 包含 `kling-video-v4_5_preview`（无论会员或非会员），纯文生视频（`text_to_video`）与单首帧/首尾帧图生视频（`image_to_video`）均默认选用 `kling-video-v4_5_preview`，并保留实时 `who_am_i` 默认分辨率与时长（有效会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`）；多模态参考、中间关键帧、视频修改，以及实时 `who_am_i` 未返回 4.5 Preview 时自动回退至实时可用的兼容模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`）。
- 旁白、对白、音乐、音效的提示词、文生音频及专业作品编辑使用[音频生成 Skill](../kling-ai-generate-audio/SKILL.md)。仅下载已有作品时直接按[任务结果](references/task-results.md#音频播放与下载)操作。
- 只查进度、展示结果或刷新作品链接：只读[任务结果](references/task-results.md)，不加载生成推荐、模型参数或创作参考。
- 新生成、编辑或已授权重试：按已选流程选型，再执行[生成提交](references/tool-workflows.md)；多步骤按依赖顺序执行。
- 充值后继续上次生成：按[恢复生成](references/tool-workflows.md#积分不足后的恢复)恢复当前会话中的原设置。只说“已充值”时检查余额；明确要求继续且已有任务编号时先查原任务，只有允许新提交时才检查余额。
- 主体库、音色库、动作库或本地文件上传：读[素材工作流](references/asset-workflows.md)。只读素材查询不提交生成任务。
- 准备生成设置或执行生成前先读[能力发现](references/capability-discovery.md)，选定当前账号可用的模型后，按[参数模块加载表](references/model-parameters.md)只读本次需要且受支持的规则。
- 授权、上传、模型或服务错误：读[故障排查](references/troubleshooting.md)。遇到「用同一生成 ID 重试」，先按[资源异常分流](references/troubleshooting.md#上传或素材引用失败)区分素材校验、生成提交与已有任务查询。需要请求示例时读[用法示例](references/prompt-examples.md)。

## 模型可见性与灰度

- `tools/list` 确定入口和外层请求结构，当前账号的 `who_am_i` 确定该入口下模型的参数、规格和素材约束。即使工具 Schema 把 `model` 列为可选，生成调用也必须传顶层 `model`。用户未指定时按下方规则选型，把模型的规范 ID 显式写入请求。
- 只有当前连接的 `tools/list` 返回目标工具，且当前账号的 `who_am_i.availableModels` 在该工具下列出目标模型时，才可展示、推荐或调用其模型名。工具数量（即使增加了全能参考或草稿转成片工具）、描述中的举例或默认模型字段不能代替实时 `who_am_i.availableModels` 的服务端权威判断。`kling-video-v4_5_preview` 的可用性严格以实时 `who_am_i.availableModels` 为准：**绝不**因 `query_membership_and_credits` 显示非会员而在本地预判“不支持 `kling-video-v4_5_preview`”，也绝不提交 `who_am_i` 未返回的模型 ID。只要实时 `who_am_i` 返回 `kling-video-v4_5_preview`，会员与非会员均按实时 `who_am_i` 的默认值与上限使用（会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`）。
- 视频默认选型严格以实时 `who_am_i.availableModels` 与输入需求为准：只要实时 `who_am_i` 包含 `kling-video-v4_5_preview`（无论会员或非会员），在纯文生视频与单首帧/首尾帧图生视频场景默认选用 `kling-video-v4_5_preview`，并保留实时 `who_am_i` 默认分辨率与时长（会员 `1080p` + `30s`，非会员 `480p` + `10s`；不得将 `1080p`/`30s` 强加给默认/上限为 `480p`/`10s` 的非会员，也不得用 `5s`/`10s` 经验覆盖会员的 `30s` 默认），在多模态参考、中间关键帧及视频修改场景选用 `omni_ref_video`（或关键帧 `image_to_video`）的可灵 4.0（`kling-video-v4_0`）；仅当实时 `who_am_i` 未返回 `kling-video-v4_5_preview` 且用户未指定模型时才自动回退至实时可用的可灵 4.0 或 4.0 Flash 并说明所选模型；仅当请求的模型或规格触发实际服务端门控限制（例如 `who_am_i` 未返回 `kling-video-v4_5_preview`，或非会员明确要求 `1080p`、`30s`/`31–45s`、`draft_to_final_video` 并返回 `AUTH.MembershipNeed` / `"This feature is not available for the current account tier."`）时，不静默换模型也不只报错停止，而是说明需有效可灵会员并给出方案一（通过实时动态官方链接或 `https://klingai.com/app/membership/membership-plan?r=26` 升级会员后继续）与方案二（经用户确认后改用当前账号实时支持的 `kling-video-v4_5_preview` 规格如 `480p`/`10s`，或实时可用的 `kling-video-v4_0` / `kling-video-v4_0_flash`）。图片默认推荐满足需求且当前可用的可灵图片 4.0；实际选型以当前账号返回的对应输出类型模型集合为准。
- 用户点名但当前筛选集合未返回时，按[能力发现](references/capability-discovery.md)补查。若模型仅支持另一输出类型，说明用途不匹配。完整发现后仍未返回时，说明当前连接未返回所请求模型。用户限定只用该型号时，到此结束。允许替代时，只列出实际可用且符合需求的模型，变更模型或媒体类型须符合用户授权。
- 重新连接、切换账号或环境后，重新发现工具和模型，不沿用先前账号的能力缓存。能力发现失败或无法确认模型属于当前集合时，不使用静态快照兜底提交。

## 创作与能力选择

本地视频选型（包括只读选型）先读取视频 Skill。普通视频将 `omni_ref_video` 纳入发现，即使没有附件。纯文本、图片、关键帧、主体库和音频输入按所选模型的实时约束构造。动作控制等专用需求按其必需能力选择入口。

用户已经明确的素材角色、模型、声音、画幅和质量要求直接采用，只询问会实质改变结果的缺失信息。用户指定且当前可用的模型优先；未指定时按输出类型选型：

| 输出类型 | 选型行为 |
| --- | --- |
| 图片 | 优先选当前图像入口已返回且符合需求的可灵图片 4.0（`kling-image-v4_0`），回退顺序见[图像生成 Skill](../kling-ai-generate-image/SKILL.md) |
| 音频 | 只选当前账号在 `text_to_audio` 或 `audio_edit` 返回的兼容模型，核对模式、音色槽位和可编辑状态 |
| 视频 | 无远程 `skill_catalog` 工作流且用户未指定模型时：只要实时 `who_am_i.availableModels` 包含 `kling-video-v4_5_preview`（无论会员或非会员），纯 `text_to_video` 与单首帧/首尾帧 `image_to_video` 默认选 `kling-video-v4_5_preview`，并严格保留实时 `who_am_i` 默认分辨率与时长（会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`；不把 `1080p`/`30s` 强加给非会员，也不用 `5s`/`10s` 覆盖会员 `30s`）；多模态参考（多图、视频、音频/`VOICE_ID`、Element）、中间关键帧或视频修改选 `kling-video-v4_0`（速度/预算优先选 `kling-video-v4_0_flash`）；仅当实时 `who_am_i` 未返回 4.5 Preview 时自动回退至实时可用的 `kling-video-v4_0` / `kling-video-v4_0_flash` 并在方案中说明。仅当请求的模型或规格触发实际服务端会员门控（如 `who_am_i` 未返回 4.5 Preview，或非会员明确要求 `1080p`、`30s`/`31–45s`、`draft_to_final_video` 并返回 `AUTH.MembershipNeed`）时，说明需有效可灵会员并提供方案一（通过实时动态官方链接或 `https://klingai.com/app/membership/membership-plan?r=26` 升级会员后继续）与方案二（确认后改用当前账号实时支持的 `480p`/`10s` 4.5 Preview 规格或实时可用兼容模型） |

新增入口只有明确支持用户的素材角色与意图时才参与选型；某入口可用的模型不得移到其他入口调用。所有选型都服从账号可见性规则，能力读取失败时停止。先满足身份/产品一致性、文字、动作和声音等必需能力，不自动提高分辨率、数量或降低要求，不能承诺尚未检查的成品质量。

查询已有作品与编辑已有作品是不同操作：状态、展示和刷新链接不生成新任务；用户明确要求编辑、变体或制作视频时，按共享流程刷新并选定源作品，再执行已授权的新步骤。多个步骤按依赖顺序执行，前一步未成功时不提交依赖它的下一步。

## 宿主与 UI

Harness 原生工具卡展示当次调用返回的媒体。查询进度、刷新链接和文本回落按[任务结果](references/task-results.md)处理。

删除主体、退出或切换账号只在用户明确要求且目标清楚时执行。上传素材、查看额度或选中主体不构成生成授权。
