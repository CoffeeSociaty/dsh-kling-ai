---
name: kling-ai-generate-video
description: 在 DeepSeek Harness 中为 Kling AI 编写视频提示词或分镜，处理缺少必需素材、准备视频生成设置（含可灵 4.5 Preview、480p 草稿转 1080p 成片、视频修改与 HDR），或执行文生视频、图生视频、草稿转成片、全能参考、关键帧和动作控制。已有任务按共享生命周期查询。
---

# Kling AI 视频生成

使用本包 `cordis.patch.yml` 中 `Plugin-DeepSeek-kling-ai` 连接的实时工具与模型定义。新创作目标（含只写提示词）先按[工作流路由](../kling-ai/references/workflow-routing.md)选择流程，续做沿用原流程。以下创作指南和默认设置只用于本地流程。直通保留原词和已确认设置，远程按已选包执行。

| 当前请求 | 本轮交付 |
| --- | --- |
| 只写提示词或分镜 | 按已选流程交付文本，本地按[运动与镜头规划](references/motion-and-shots.md)创作。无需查询账号、选模型、上传或询问是否生成 |
| 缺少必需素材 | 只索取缺失素材并说明用途，例如请提供商品图作为首帧。等素材补齐后再准备设置 |
| 只准备最终生成设置 | 发现兼容的工具和模型，给出模式、模型、提示词摘要、时长、分辨率、用户要求的动态范围（HDR 或 SDR）、比例、数量、镜头结构、素材角色及需要披露的计费信息，等待用户确认 |
| 已授权生成 | 按下方工作流程准备并提交一次，已有授权的同一步无需再次确认 |
| 480p 草稿转 1080p 成片（`draft_to_final_video`） | 先通过 `query_tasks` 确认目标 480p 草稿已完成、未过期（`sampleInfo.isExpired` 不为 `true`）且 `canUpscaleFinal=true`，取最新 `workRef`；通过 `query_membership_and_credits` 核实有效会员身份与余额并取得用户确认后，调用一次 `draft_to_final_video`（`model: "kling-video-v4_5_preview"`，`arguments: [{"name": "source_work", "value": "<最新 workRef>"}]`，省略服务端自动恢复的 `prompt` 与 `inputs`） |
| 修改/编辑已有视频（`omni_ref_video`） | 无独立 `video_edit` 工具；先通过 `query_tasks` 刷新源任务取 `works[].url`（严禁传 `workRef`）或上传本地视频，在 `omni_ref_video`（`kling-video-v4_0`）的 `video_1`（`inputType: "URL"`）传入。要求视频短边 `>= 700px`（`inputs.video_*:shortEdgePx >= 700`）且时长 `3`–`30`s：`480p` 草稿不可直接修改（须先经 `draft_to_final_video` 升为 `1080p`），`1080p` 且 `<= 30s` 可修改，`1080p` 且 `> 30s` 不可修改 |
| 只查已有任务 | 直接按[任务结果](../kling-ai/references/task-results.md)查询已知任务编号 |

## 使用约定

- 使用本机 `mcp-remote` 的浏览器 OAuth。不索取或暴露 API key、token、cookie、授权头及上传票据。用户要求的作品预览/下载 URL 可以返回，但不写入日志或用作永久标识。
- 收费生成前列出模型、提示词、时长或分辨率、画幅、数量和灵感值消耗说明，等待用户确认本次设置后再提交。
- 每个明确授权的生成步骤只提交一次；多个不同任务及跨媒体依赖按共享流程串行执行。绝不自动重试失败或结果不明确的生成。
- 在运行时发现实时工具和模式定义。不要根据示例硬编码模型名称、输入角色、时长值或多镜头字段。
- 需要时，通过远程上传工具上传附带媒体，并保留准确的返回引用。

使用主体库、动作库或本地素材上传时，先读[素材工作流](../kling-ai/references/asset-workflows.md)。

生成前按[能力发现](../kling-ai/references/capability-discovery.md)获取候选，遵守[账号可见性](../kling-ai/SKILL.md#模型可见性与灰度)。选定模型后读取[参数模块加载表](../kling-ai/references/model-parameters.md)，只加载满足触发条件的文件；提交时读[生成流程](../kling-ai/references/tool-workflows.md)。只查已有任务直接读[任务结果](../kling-ai/references/task-results.md)。

## 默认视频推荐、可见性与两套兜底方案

`kling-video-v4_5_preview` 的可用性、字段级能力与远程工作流指针严格以实时 `who_am_i`（`availableModels`、`description`、`inputs[].description`、`arguments[]`）为唯一服务端权威，始终优先于本插件静态摘要：**绝不**因 `query_membership_and_credits` 显示非会员而在本地预判“账号不支持 `kling-video-v4_5_preview`”，也绝不提交 `who_am_i` 未返回的模型 ID。当实时 `who_am_i` 指示为所请求的能力（如多图参考或专项流程）调用特定 `skill_catalog` 工作流 ID 时，直接以该精确 ID 调用 `skill_catalog` 并遵循加载后的工作流（工具 Schema 声明顶层 `workflowSource` 时按声明传入），不得本地拦截或强行改换其他模型／工具。只要实时 `who_am_i` 返回 `kling-video-v4_5_preview`，会员与非会员均按实时 `who_am_i` 的默认值与上限使用（会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`）。

当无远程 `skill_catalog` 工作流接管时：

1. **用户未指定视频模型时**：
   - **实时 `who_am_i` 包含 `kling-video-v4_5_preview`（无论会员或非会员）**：
     - **纯文生视频（`text_to_video`）**与**单首帧或首尾帧图生视频（`image_to_video`，`first_image` 必填，不支持仅尾帧；不含中间关键帧 `keyframe_*`、参考视频/音频、主体 Element）**：默认选用**可灵 4.5 Preview（`kling-video-v4_5_preview`）**，并严格保留实时 `who_am_i` 默认分辨率与时长（有效会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`）。**不得**把 `1080p` 或 `30s` 强加给实时 `who_am_i` 默认/上限为 `480p`/`10s` 的非会员，也**不得**用非 4.5 模型的 `5s`/`10s` 时长经验值覆盖会员的 `30s` 默认，或把会员默认 `1080p` 静默降档为 `480p`（仅在用户明确要求草稿/快速预览/省灵感值时选 `480p`）。
     - **多图参考、视频参考、音频/音色参考（`VOICE_ID`）、主体 Element、中间关键帧（`keyframe_*`）及视频修改/编辑**：先检查实时 `who_am_i`（`description`、`inputs[].description`）是否为所请求的能力（如多图参考）声明了 `skill_catalog` 工作流指针，有则按该精确 ID 调用 `skill_catalog` 并遵循加载后的工作流；未声明此类指针时，默认选用 `omni_ref_video`（或关键帧 `image_to_video`）的**可灵 4.0（`kling-video-v4_0`）**（速度或节省灵感值优先时选**可灵 4.0 Flash `kling-video-v4_0_flash`**）。
   - **实时 `who_am_i` 未返回 `kling-video-v4_5_preview`**：自动回退至该账号实时 `who_am_i` 中可用的兼容模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`），并在待确认设置方案中明确说明所选模型。
2. **仅当请求的模型或规格受实际服务端会员门控时**（例如 `who_am_i` 未返回 `kling-video-v4_5_preview`，或非会员明确要求 `1080p`、`30s`/`31–45s`、`draft_to_final_video` 并返回 `"This feature is not available for the current account tier."` / `AUTH.MembershipNeed`）：
   - **不得静默切换模型**，也**不得只报错停止而不给替代方案**（同时不重新登录、不切换区域、不重试、不调用 `feedback`）。向用户说明当前请求需有效可灵会员，并清晰给出**两套可选方案**由用户决定：
     - **方案一 — 开通 / 升级可灵会员**：前往可灵官方网站查看套餐并升级（优先使用 MCP `tools/list` / `query_membership_and_credits` 返回的动态官方链接，或访问国内官方会员计划页 `https://klingai.com/app/membership/membership-plan?r=26`），升级后回到当前会话继续；
     - **方案二 — 改用当前账号实时支持的规格或模型**：继续使用当前账号实时 `who_am_i` 支持的 `kling-video-v4_5_preview` 规格（如 `480p`/`10s`），或切换为实时 `who_am_i` 中可用的兼容模型（如**可灵 4.0 `kling-video-v4_0`** 或**可灵 4.0 Flash `kling-video-v4_0_flash`**——若原请求为 31–45s 或 `draft_to_final_video` 则同步说明限制与替代方式），待用户确认后再提交。
3. **非 4.5 视频模型（如 `kling-video-v4_0` 及测试固件模型）**：保持普通交付 `<=1080p`（绝不自动升档至 `4K`/`8K`）及 `5s`/`10s` 时长经验规则不变；明确要求或已确认的设置优先。

本地准备或提交视频生成时读取[全能参考与可灵 4.5 / 4.0 视频推荐](references/omni-video.md)，按[视频候选入口](../kling-ai/references/capability-discovery.md#视频候选入口)查询实时模型与参数。

用户明确指定其他入口时，按其当前模型能力处理；动作迁移使用 `motion_control`，必填主体图，动作库 `motionId` 与来源视频二选一，具体绑定按[素材工作流](../kling-ai/references/asset-workflows.md#动作库与动作控制)执行。发现失败时说明无法读取能力并停止选型；重新连接后刷新实时能力。

## 工作流程

1. 记录模型限制、素材角色、声音、时长、画幅、分辨率、动态范围（HDR 或 SDR）、数量和镜头要求。按实时响应筛选能同时满足这些要求的“工具 + 模型”，再排序推荐。然后按参数模块加载表处理实际规格、输入和声音需求。
2. 仅在本地新建、编辑或制作变体时读[运动与镜头规划](references/motion-and-shots.md)，按本次用途选定一个镜头画像，用它检查已有提示词或指导新写。查询和已授权的原参数重试免读。产品展示、UGC、讲解、多镜头或社交格式需要进一步场景决策时再加读[场景模式](references/scene-patterns.md)。
3. 内部明确成品用途、必须保留的主体与目标动作。只询问会阻断执行或造成明显误解的素材、对白及冲突要求；普通运镜、光线和未指定的可选参数可合理选择，不要求用户逐项填写。
4. 逐字复用已达标的提示词，按需局部修改或新写。需要落实抽象质量要求时，使用光线、材质、景深和构图等可见细节。选型完成后再按需上传素材，上传失败时停止准备该请求。
5. 对照用户要求检查实际传参，尤其是顶层 `model`、模型要求的提示词和首帧槽位。用户明确要求分辨率或 HDR 时，核对同一入口、所选模型的枚举和组合条件，并按 [HDR 视频输出](../kling-ai/references/model-parameters.md#hdr-视频输出)校验 HDR 请求。准备设置时交付方案后结束。已授权生成时按生成流程完成余额查询与单次提交，受理后转任务结果流程。不要为了比较模型自动生成多份，也不在预览后未经请求再生成正式成片。

## 创作约束

- **可灵 4.5 Preview（`kling-video-v4_5_preview`）规格与首尾帧规则**：`text_to_video` 与 `image_to_video` 支持 `duration` `3`–`45`s（1 秒步长，会员默认 `30`、非会员默认 `10`）、`resolution` 会员默认 `1080p`、非会员默认 `480p`（均以实时 `who_am_i` 为准）、`aspect_ratio` `auto`（默认）/`21:9`/`16:9`/`4:3`/`1:1`/`3:4`/`9:16`、`imageCount` `1`–`4`（默认 `1`，`> 1` 需 VIP）、`prompt` 上限 `maxPromptTokens`（`16000`）。在 `image_to_video` 中 **`first_image` 为必填项**，支持**仅首帧（`first_image`）**或**首帧 + 尾帧（`first_image` + `tail_image`）**，**不支持仅尾帧（无 `first_image` 的 `tail_image`）**；传入 `first_image` 时允许显式空提示词 `""`；不支持中间 `keyframe_*`、参考音视频与主体 Element。
- **480p 草稿元数据与升级（`draft_to_final_video`）**：`480p` 草稿在 `query_tasks` 中返回 `sampleInfo`（`isSample`、`ttlDays`、`expireTime`、`isExpired`、`expireTip`）、`canUpscaleFinal` 与 `workRef`。无交互查看器做文本回落交付时，须向用户展示 `sampleInfo.expireTip`（或 `ttlDays` / `expireTime`）和 `canUpscaleFinal`；升级成片时仅对未过期且 `canUpscaleFinal=true` 的草稿传 `model: "kling-video-v4_5_preview"` 与 `source_work`（最新 `workRef`），省略 `prompt` 与 `inputs`。
- 参考角色、帧顺序、组合上限、声音控制与输出规格只按选定模型加载适用模块。未支持的输入不能静默丢弃或转成纯文本；不猜字段、型号或枚举，不切账号/端点试探。

提示词聚焦用户目标的动作与视觉，不添加未要求的旁白、画面文字、额外角色或功效。单镜头与多镜头依用户叙事需求选择，并与实际支持的参数一致；不为增加镜头自动拆成多个收费任务。

## 质量门禁

提交前，将提示词与实际参数对齐：时长、画幅、单/多镜头和声音开关一致；动作有起点、过程和落点，首尾帧之间可过渡，多镜头连续性明确。对于广告和讲解视频，确保每个镜头有清楚的传播目的。

生成后，宿主可检查视频时查看开头、关键动作、转场与结尾，检查身份漂移、产品变形、闪烁、动作突变和裁切；需要对白/声音时还要听取音轨，检查台词、口型与原声意图。只有封面或抽帧时，不据此声称运动或音频合格；检查与后续改进按[共享规则](../kling-ai/references/task-results.md#成品检查与迭代)执行。

## 失败处理

- 授权失败：按[授权排查](../kling-ai/references/troubleshooting.md#未授权或未连接)恢复浏览器授权。
- 会员等级限制（仅当实际触发服务端门控：`who_am_i` 未返回 4.5 Preview，或非会员明确指定 `1080p`、`30s`/`31–45s`、`draft_to_final_video` 并返回 `AUTH.MembershipNeed` / `"This feature is not available for the current account tier."`）：说明当前请求的模型或规格需有效可灵会员（`imageCount > 1` 需 VIP），并向用户提供两套方案选择——**方案一**：通过实时元数据返回的动态官方链接或国内官方会员计划页 `https://klingai.com/app/membership/membership-plan?r=26` 开通/升级会员后回到当前会话继续；**方案二**：经用户确认后改用当前账号实时支持的 `kling-video-v4_5_preview` 规格（如 `480p`/`10s`）或实时 `who_am_i` 中可用的兼容模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`）。不重新登录、不切换区域、不重试、不调用 `feedback`、也不静默换模型。
- 参数或模型无效：刷新能力并准备修正方案；已提交的生成仍遵守共享流程，不因修正参数自动重提。
- 图生视频或全能参考返回资源无效：按[资源异常分流](../kling-ai/references/troubleshooting.md#上传或素材引用失败)核对首帧和参考素材。已有本次视频任务编号时恢复该任务；源图片或参考作品的编号只用于查源素材。
- 积分不足：按[恢复生成](../kling-ai/references/tool-workflows.md#积分不足后的恢复)保留本次视频的模型、规格、提示词和参考素材。图生视频续跑时核对原首帧槽位及素材有效性；收到“充值好了，继续生成”后按原设置恢复。
- 响应丢失：按任务结果流程恢复或报告未知，不得盲目重放生成调用。
- 提供方失败：按共享流程概括原因、过滤敏感信息并保留任务 ID；不要自动重新提交。
