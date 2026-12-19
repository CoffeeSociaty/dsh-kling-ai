# 按账号发现能力

仅在准备生成设置、执行生成或选择模型时读取。只写提示词或分镜、索取缺失素材、查询任务、额度或素材时无需模型清单。

## 发现顺序

1. 从当前连接取得完整 `tools/list`（处理全部分页），只将实际存在且符合用户意图的入口作为候选。发现失败不能当作空列表或旧能力。
2. 实时 `who_am_i` schema 支持 `tools` 时，传入非空的候选工具集合。普通请求只查相关入口，视频按下方候选规则查找。用户明确要求最新视频模型时，覆盖实际工具描述中支持同一输出类型与意图的入口。未声明的筛选参数不得传入。
3. 以本次 `who_am_i.availableModels` 为账号能力的权威来源，在候选入口的 `models` 内匹配规范名/别名；否则按核心选型规则筛选。用户点名模型但当前筛选结果未命中时，补查当前连接其余已发现的生成入口，区分模型未返回与模型仅支持另一种输出类型；补查仅用于诊断，不能将其他媒体类型的模型当作本次生成候选。未返回、约束无法满足的模型不作为候选，不读取其推荐文档、不猜测其规格。
   - **实时 `who_am_i` 字段级权威**：实时 `who_am_i` 中各模型的 `description`、`inputs[].description` 与 `arguments[]` 所声明的模型能力、支持的输入组合、音频／音效行为（包括未声明独立声音开关时的提示词驱动原生音频）以及远程工作流指针，始终优先于本插件的静态摘要或示例。
   - **通用 `skill_catalog` 指针转发**：当实时 `who_am_i`（模型 `description` 或 `inputs[].description`）指示调用 `skill_catalog` 加载特定工作流 ID 以处理所请求的能力（如多图参考或专项流程）时，直接以该精确 ID 调用 `skill_catalog` 并遵循加载后的工作流（若工具 `inputSchema` 声明顶层 `workflowSource` 则按声明传入），不得本地拦截或强行改换其他模型／工具；未声明此类指针时，路由至实时 `who_am_i` 中声明兼容的工具／模型（如混合多模态参考走 `omni_ref_video`）。
4. 选定一个“工具 + 模型”后，只以该模型完整的 `arguments`、`inputs` 和组合约束构造本次请求。保留必填项、默认值、枚举和说明中的依赖/互斥限制，不把其他模型的参数带入。按[参数模块加载表](model-parameters.md)决定还需读哪些文档。

## 音频候选与灰度门控

调用 `text_to_audio`、`audio_edit`、`voice_*`、为 `voice_create` 上传本地文件，或在 `omni_ref_video` 中绑定 `VOICE_ID` 前，必须先核对当前连接的实时 `tools/list` 并查询 `who_am_i`。文生音频只查当前连接实际暴露的 `text_to_audio`，编辑已有作品查 `audio_edit`。核对账号返回的模型、模式、`count`、音色输入槽位及提示词长度限制。只有模型槽位的 `allowedInputTypes` 含 `VOICE_ID` 时才绑定音色 ID。若工具不在 `tools/list` 中、`who_am_i` 未返回模型，或服务端返回灰度/白名单/权限拒绝，直接向用户说明该功能正在灰度放量、当前账号暂未开通，随即停止（不重新登录、不切换区域/渠道、不重试、不调用 `feedback`）。用户只要提示词或下载已有作品时，无需发现生成模型。

## 视频候选入口

文生视频比较实际存在的 `text_to_video` 与 `omni_ref_video`，图生视频比较 `image_to_video` 与 `omni_ref_video`，480p 草稿转 1080p 成片查询 `draft_to_final_video`，视频修改/编辑或多模态混合参考查询 `omni_ref_video`。关键帧、主体库和音频参考只查声明相关能力的入口。

`kling-video-v4_5_preview` 的可用性严格以实时 `who_am_i.availableModels` 为唯一服务端权威：**绝不**因 `query_membership_and_credits` 显示非会员而在本地预判“账号不支持 `kling-video-v4_5_preview`”，也绝不提交 `who_am_i` 未返回的模型 ID：
- 无远程 `skill_catalog` 工作流且用户未指定视频模型时：只要实时 `who_am_i` 包含 `kling-video-v4_5_preview`（无论会员或非会员），纯 `text_to_video` 与单首帧/首尾帧 `image_to_video`（`first_image` 必填，不支持仅尾帧）默认选用 `kling-video-v4_5_preview`，并严格保留实时 `who_am_i` 返回的默认分辨率与时长（有效会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`；不得把 `1080p`/`30s` 强加给默认/上限为 `480p`/`10s` 的非会员，也不得用 `5s`/`10s` 经验覆盖会员的 `30s` 默认）。涉及多图参考或其他专项能力时，先检查实时 `who_am_i`（`description`、`inputs[].description`）是否声明了 `skill_catalog` 工作流指针，有则按该精确 ID 调用 `skill_catalog` 并遵循加载后的工作流；未声明此类指针时，多模态参考（多图、参考视频、参考音频/`VOICE_ID`、Element）、中间关键帧或视频修改默认选 `omni_ref_video`（或关键帧 `image_to_video`）的 `kling-video-v4_0`（速度或预算优先选 `kling-video-v4_0_flash`）；仅当实时 `who_am_i` 未返回 `kling-video-v4_5_preview` 时才自动回退至该账号实时 `who_am_i` 可用的兼容模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`）并在方案中说明所选模型。
- 仅当请求的模型或规格受实际服务端会员门控限制（例如 `who_am_i` 未返回 `kling-video-v4_5_preview`，或非会员明确要求 `1080p`、`30s`/`31–45s`、`draft_to_final_video` 并返回 `AUTH.MembershipNeed` / `"This feature is not available for the current account tier."`）时，不静默切换模型，也不只报错停止：说明当前请求需有效可灵会员，并给出两套方案供用户选择——**方案一**：通过实时元数据中的动态官方链接或国内官方会员计划页 `https://klingai.com/app/membership/membership-plan?r=26` 开通/升级可灵会员后在本会话继续；**方案二**：经用户确认后改用当前账号实时支持的 `kling-video-v4_5_preview` 规格（如 `480p`/`10s`）或实时 `who_am_i` 可用模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`，若原请求为 31–45s 或 `draft_to_final_video` 则同步说明限制与替代方式）。（不重新登录、不切换区域、不重试、不调用 `feedback`。）

用户限制入口或型号时按其范围筛选。动作迁移等专用需求发现声明该能力的入口。相关入口已成功发现但未返回兼容模型时，按[视频选型规则](../../kling-ai-generate-video/references/omni-video.md)处理。发现过程失败时刷新连接或报告具体问题，无法确认能力时停止。

## 复用与边界

- 同一次生成准备的选型和传参复用一次成功的能力响应；变更到未查询的入口时补读，不因读另一份 MD 重复请求。
- 过滤响应只覆盖所请求的入口，不能据此断言其他入口不可用或整个账号不支持某模型。补查仍未完成时，只说明“已查询的图像/视频入口未返回所请求模型”。用户改变规格后，已排除的模型可按新要求重新评估。
- 重新连接、切换账号/端点、用户说明会员权益已变化、收到能力变更通知或模型/参数被拒绝时，清除旧选型依据并重新发现。不得用会员名称、客户端版本、工具数量推断权限。
- 用户明确说明所请求模型已开通，但完整发现仍未返回时，按[模型能力不一致](troubleshooting.md#模型能力不一致)排查；这属于待查差异，不直接判定账号未获权限，也不自动回退旧模型提交。
- 未开放的枚举不从描述举例、历史记录或静态文档补入。用户要求的规格不支持时，说明当前限制与实际可用选项，不静默降低规格或探测生成。
- 工具描述、会员页或示例与 `who_am_i` 的模型能力不一致时，以 `who_am_i` 为准。若其返回缺失、失败，或无法按工具 `inputSchema` 编码合法请求，刷新相关发现；仍不一致则停止提交，不用其他来源补齐能力。
- 筛选能力按当前 `who_am_i` 的 `inputSchema` 使用；仅声明工具级筛选时，不虚构 `models`、`fields` 等查询参数。过滤工具能减少返回内容；对响应再做选择不能撤销已经进入上下文的 token。
- 本包不存账号能力快照或机密信息。可以在本次上下文保留选定模型的完整约束；不要向用户复述整份 schema、账号字段或未选模型列表。
- 会员套餐、当前余额和模型灰度分别判断：套餐说明提供权益背景，余额用实时额度响应，模型/规格用当前 `availableModels`。网页账号不自动视为 MCP 授权账号；官网权益不补入 MCP 未返回的模型或参数。仅当用户询问会员或遇到明确权益错误时，按[会员排查](troubleshooting.md#会员权益与可用能力)查看官网说明。
