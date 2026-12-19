# 全能参考与可灵 4.5 / 4.0 视频推荐

## 默认视频模型、可见性与两套兜底规则

候选是当前账号实际返回的“工具 + 模型”组合，并须完整满足素材、声音、时长与输出要求。先按[视频候选入口](../../kling-ai/references/capability-discovery.md#视频候选入口)查询相关视频入口的模型响应。

1. **可用性、字段级能力与远程工作流指针严格以实时 `who_am_i` 为唯一服务端权威**：
   - **绝不**把 `query_membership_and_credits` 显示非会员视为“账号不支持 `kling-video-v4_5_preview`”，也绝不提交 `who_am_i` 未返回的模型 ID。
   - 模型能力、支持的输入组合、音频／音效行为（含未声明独立声音开关时的提示词驱动原生音频）及远程工作流指针均以实时 `who_am_i`（`description`、`inputs[].description`、`arguments[]`）为准，优先于本插件静态摘要：当实时 `who_am_i` 指示为所请求的能力（如多图参考或专项流程）调用特定 `skill_catalog` 工作流 ID 时，直接以该精确 ID 调用 `skill_catalog` 并遵循加载后的工作流（工具 Schema 声明顶层 `workflowSource` 时按声明传入），不得本地拦截或强行改换其他模型／工具。
   - 只要实时 `who_am_i` 返回 `kling-video-v4_5_preview`，会员与非会员均默认可用，并严格遵循实时 `who_am_i` 返回的默认分辨率、默认时长与约束（有效会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`）。
2. **当无远程 `skill_catalog` 工作流激活且用户未指定视频模型时**：
   - **实时 `who_am_i` 包含 `kling-video-v4_5_preview`（无论会员或非会员）**：
     - **纯文生视频（`text_to_video`）**与**单首帧或首尾帧图生视频（`image_to_video`，`first_image` 必填，不支持仅尾帧；无中间关键帧 `keyframe_*`、无参考视频/音频、无主体 Element）**：默认选用**可灵 4.5 Preview（`kling-video-v4_5_preview`）**，并严格保留实时 `who_am_i` 默认分辨率与时长（有效会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`）。**不得**把 `1080p` 或 `30s` 强加给实时 `who_am_i` 默认/上限为 `480p`/`10s` 的非会员，也**不得**用 4.0 等其他模型的 `5s`/`10s` 时长经验值覆盖会员的 `30s` 默认，或把会员默认 `1080p` 静默降为 `480p`（仅用户明确要求草稿/快速预览/省灵感值时选 `480p`）。
     - **多图参考、参考视频、参考音频 / `VOICE_ID`、主体 Element、中间关键帧（`keyframe_*`）或视频修改/编辑**：先检查实时 `who_am_i`（`description`、`inputs[].description`）是否为所请求的能力（如多图参考）声明了 `skill_catalog` 工作流指针，有则按该精确 ID 调用 `skill_catalog` 并遵循加载后的工作流；未声明此类指针时，默认选用 `omni_ref_video`（或关键帧 `image_to_video`）的**可灵 4.0（`kling-video-v4_0`）**（速度或节省灵感值优先时选**可灵 4.0 Flash `kling-video-v4_0_flash`**）。
   - **实时 `who_am_i` 未返回 `kling-video-v4_5_preview`**：自动回退至该账号实时 `who_am_i` 中可用的兼容模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`），并在待确认设置中明确说明所选模型。
3. **仅当请求的模型或规格受实际服务端会员门控时**（例如 `who_am_i` 未返回 `kling-video-v4_5_preview`，或非会员明确要求 `1080p`、`30s`/`31–45s`、`draft_to_final_video` 并返回 `"This feature is not available for the current account tier."` / `AUTH.MembershipNeed`）：
   - **不得静默切换模型**，也**不得只报错停止而不提供替代方案**（同时不重新登录、不切区域、不重试、不调用 `feedback`）。说明当前请求需有效可灵会员，并给出**两套清晰方案**供用户选择：
     - **方案一 — 开通 / 升级可灵会员**：在可灵官网查看套餐并升级（优先使用 MCP `tools/list` / `query_membership_and_credits` 返回的动态官方链接，或访问国内官方会员计划页 `https://klingai.com/app/membership/membership-plan?r=26`），升级后回到本会话继续；
     - **方案二 — 改用当前账号实时支持的规格或模型**：继续使用当前账号实时 `who_am_i` 支持的 `kling-video-v4_5_preview` 规格（如 `480p`/`10s`），或切换至账号实时 `who_am_i` 中可用的兼容模型（如**可灵 4.0 `kling-video-v4_0`** 或**可灵 4.0 Flash `kling-video-v4_0_flash`**；若原请求为 31–45s 或 `draft_to_final_video` 则同步说明限制与替代方式），待用户确认后再提交。
4. **非 4.5 视频模型（如 `kling-video-v4_0` 及测试固件模型）**：保持普通交付 `<=1080p`（绝不自动升档至 `4K`/`8K`，Flash 模型按其实时枚举如 `720p`）与 `5s`/`10s` 时长经验规则不变。用户指定且当前可用、满足需求的模型始终优先；无兼容 4.0 且用户允许替代时才选其他兼容实时默认模型，若用户硬性限定且拒绝替代则报告未满足条件并停止。

## 可灵 4.5 Preview、`draft_to_final_video` 与视频修改

- **`text_to_video` 与 `image_to_video`（`kling-video-v4_5_preview`）**：`duration` `3`–`45`s（1 秒步长，会员默认 `30`、非会员默认 `10`），`resolution` 会员默认 `1080p`、非会员默认 `480p`（均以实时 `who_am_i` 为准），`aspect_ratio` `auto`（默认）、`21:9`、`16:9`、`4:3`、`1:1`、`3:4`、`9:16`，`imageCount` `1`–`4`（默认 `1`，`> 1` 需 VIP），`prompt` 上限 `maxPromptTokens`（`16000`）。
- **`image_to_video` 首尾帧规则（`kling-video-v4_5_preview`）**：`first_image` **必填**；支持**仅首帧（`first_image`）**或**首帧 + 尾帧（`first_image` + `tail_image`）**，**不支持仅尾帧（无 `first_image` 的 `tail_image`）**；有 `first_image` 时允许显式传空字符串 `prompt: ""`；不支持中间 `keyframe_*`、参考音视频与主体 Element。
- **`draft_to_final_video`（480p 草稿升级 1080p 成片）**：将已完成且未过期（`query_tasks` 中 `canUpscaleFinal=true` 且 `sampleInfo.isExpired` 不为 `true`）的 `480p` 草稿升级为 `1080p` 成片，传 `model: "kling-video-v4_5_preview"` 与 `arguments: [{"name": "source_work", "value": "<最新 workRef>"}]`，**省略 `prompt` 与 `inputs`**（均由服务端恢复）；须具备有效可灵会员、用户明确授权及提交前余额检查。
- **`query_tasks` 草稿元数据**：`480p` 草稿返回 `sampleInfo`（`isSample`、`ttlDays`、`expireTime`、`isExpired`、`expireTip`）、`canUpscaleFinal` 与 `workRef`；未挂载交互查看器做文本回落交付时，须向用户展示 `sampleInfo.expireTip`（或 `ttlDays` / `expireTime`）与 `canUpscaleFinal`。
- **视频修改 / 编辑（`omni_ref_video`）**：**没有独立的 `video_edit` 工具**。视频修改通过 `omni_ref_video`（`kling-video-v4_0`，在 `video_1` 以 `URL` 传入 `works[].url`，**绝不传 `workRef`**）执行，要求输入视频短边 `>= 700px`（`inputs.video_*:shortEdgePx >= 700`）且时长 `3`–`30`s：
  - `480p` 草稿不可直接修改（须先经 `draft_to_final_video` 升级为 `1080p` 成片）；
  - `1080p` 且时长 `<= 30s` 的视频可修改；
  - `1080p` 且时长 `> 30s`（31–45s）的视频不可修改。

## 路由与输入

- 用户点名可灵 4.0 或可灵 4.0 Flash 时，按当前账号返回的完整型号匹配。标准版的图生视频可使用首帧、尾帧和中间关键帧，全能参考可组合图片、视频、音频和主体。Flash 的图生视频使用单张首帧，全能参考可组合图片、视频和主体。独立音频参考以所选模型的音频输入槽位为准，同步声音和原声保留按输出参数处理。
- 文本、图片、视频、主体或音频的全能参考使用 `omni_ref_video`；逐项确认所选模型支持输入类型，不能用工具描述中的泛化能力代替模型声明。
- 纯文本可使用允许无素材输入的全能参考模型。关键帧要求模型明确支持对应的首帧、尾帧或有序帧角色。动作迁移使用实际支持该意图的模型。工具和模型参数必须按实时组合使用。
- 明确要求静音时，在推荐前筛掉缺少声明的关闭方式且无明确静音保证的组合。检查生成声音和源视频原声是否都会关闭。工具名称、缺少声音字段或提示词中的“静音”均无法确认输出静音。
- 可灵 4.0 在文生视频、图生视频与全能参考入口的 HDR 能力与兼容分辨率（例如 `1080p` 或实时声明支持的其他 HDR 分辨率）以当前账号的 `who_am_i` 实时声明为准，不要默认假设支持 `4K`。可灵 4.0 Flash 当前提供 `720p`。明确要求 HDR 或指定分辨率（如 `4K`）时，仅保留实时声明兼容的候选，按 [HDR 视频输出](../../kling-ai/references/model-parameters.md#hdr-视频输出)处理；不支持时说明限制并询问用户，不静默降档。

选定模型后通过[参数模块加载表](../../kling-ai/references/model-parameters.md)处理规格、素材与声音。

## 主体库与音频输入

- 用户要求使用主体库角色时，先读[主体复用流程](../../kling-ai/references/asset-workflows.md#将主体用于生成)：按名称列出并解析真实 ID，读取详情，确认所选全能参考模型支持该资源类型。将主体绑定到 `arguments[]` 的 `elements` JSON 数组字符串，并在提示词用 `<<<实际主体ID>>>` 引用；不要仅写角色名称或要求用户重复上传库中素材。绑定字段与引用语法如有实时更新，以模型声明为准。
- 需要个人或官方音色时，先核对实时 `tools/list` 与 `who_am_i`（若音色工具缺失或 `VOICE_ID` 未开放/被灰度拒绝，直接说明该功能正在灰度放量、当前账号暂未开通并停止，不重新登录、不切换区域/渠道、不重试、不调用 `feedback`），再经[音色库](../../kling-ai/references/asset-workflows.md#音色库与个人音色)解析音色 ID。仅当实时模型在 `audio_1` 等槽位声明 `VOICE_ID` 时，传 `{name, inputType: "VOICE_ID", voiceId}`；若同时接受 URL，两种输入共同计入音频及总参考数上限。
- 用户提供音频时，读取[声音与音频](../../kling-ai/references/audio-options.md)，把素材放入 `inputs[]` 中模型声明的音频槽位，使用真实可访问的素材引用，并按声明在提示词引用。明确其用途是节奏、音乐、声音参考还是其他受支持用途；会影响结果且用途不明时先澄清。音频输入与生成声音开关分别校验，不以打开声音开关代替传入音频。
- 主体库、图片、视频和音频可以按模型声明组合使用；提交前读取[参考输入限制](../../kling-ai/references/reference-inputs.md)，核对各类上限、组合总量、时长和互斥条件。Element 不替代必填图片，音频不占用图片或视频槽位；不能静默遗漏用户指定的任何参考素材。
