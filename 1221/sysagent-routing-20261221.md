# SysAgent 分路修改对照 · 2026 年 12 月 18 日和 21 日

分支 `personal/rxy/rag_v2`。每条改动都摘录了对应版本的源码或 Prompt。点击「原本」和「现在」可以查看原文件及所在行。新增规则单独注明，原有规则是否保留也一并说明。

## 一、12 月 18 日（周五）｜统一直答、澄清、承接和技能边界

[修改前的版本 af5ce10](https://gitcode.com/AISF_Blue/SysAgent/commit/af5ce10ef26c20f385aae61ab87427371794da87) → [周五提交 0a2513e](https://gitcode.com/AISF_Blue/SysAgent/commit/0a2513efa0efbb933545801cc2196433aa2ee4f3)

### 1.1 “蒙太奇是什么意思”可以直答

**改动**　Q3 Prompt [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L97)是「新增的知识解释、因果分析、真假判断、公开事实核查都属于信息查询，不属于 no_skill。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L93)是「稳定常识、概念原理（如解释蒙太奇）、语言用法、简单计算、通用建议与简单创作（话术、文案、短计划、小故事）选 no_skill。」

**改写原因**　旧版前面要求把新知识交给查询，后面又允许概念直答。统一后，解释常见术语可以直接答，核实具体事实仍交后台。

### 1.2 简短文案可以直答，事实核验和完整方案要承接

**改动**　Talker 输出提醒[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L185)是「但内容推荐（歌曲、影视、书籍）、长文档生成、带“官方说法/权威来源/依据”的查询不在此列，标 TRANSITION。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L186)是「但内容推荐（歌曲、影视、书籍）、长文档生成、复杂解释、事实核验、具体影片的新知识查询和要求权威来源的查询不在此列，标 TRANSITION。」

**改写原因**　直答会结束本轮。问题即使只有几个字，也可能需要查资料。系统说明、判型规则和最后的输出提醒都要给这类请求留下慢路径。

### 1.3 快路由不能假定自己看到了播放页面

**改动**　Q1 Prompt [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L71)是「输入、真实历史或明确的页面/账户都不能定位对象时答 Y，不能让检索替用户决定要查谁。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L71)是「只能使用当前输入、真实对话历史和已经明确传入当前上下文的事实定位对象。当前 App 页面、正在播放内容或账户状态没有在当前输入或对话上下文中出现时，不能补成已知对象。」

**改写原因**　“这部电影有没有续集”需要先确定作品。系统可能读到的页面信息，只有实际传进上下文后才能使用。

### 1.4 缺片名要问，关字幕不用问

**改动**　Talker 澄清 Prompt [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L50)是「缺少只有用户能补的信息，且无法从真实历史、正常检索或 App 页面/账户取得，只问一个最关键的问题。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L26)是「只说“当前这部电影”且无片名线索 → CLARIFY 问片名，不能假定能读取播放页面。关闭字幕、调节播放音量、跳过片头、换台只需操作播放器，不需要知道片名 → TRANSITION。」

**改写原因**　查剧情或版本必须先知道是哪部片，控制播放器只需要明确动作。Talker 已判型时，仍由 Talker 决定是否澄清。

### 1.5 Talker 已承接，快路由不能再改成直答或澄清

**改动**　路由决策源码[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/nodes/channel/ChannelStart.cpp#L677)是

```cpp
workflowCtx.interactionContext.jevRouteDecision = "direct_reply";
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/nodes/channel/ChannelStart.cpp#L806)是

```cpp
effectiveDecision = SysAgent::FinalizeLlmRoute(
    effectiveDecision, assessTransition && transitionResult.type == "TRANSITION");
```

**改写原因**　原先直答、澄清和提参分支各自写结果。现在先完成提参，再统一决定去向。已经承接的请求，有可用技能就直转，否则交给 Thinker，避免用户听到承接后任务被取消。

### 1.6 快路径 general-query 从只查天气改为也能处理简短服务

**改动**　快路由 Prompt [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L133)是「仅支持天气查询。处理天气类信息查询请求；其他通用信息、内容生成类请求不选本技能。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/general-query/SKILL.md#L5)是「只处理天气查询（含历史气象和预警）及可用简短回复完成的通用信息服务。常识和简单创作走 no_skill。需要完整查询、核验依据、长文档、复杂解释或方案制定时选 other，交给慢路径的 general-query。」

**改写原因**　快路径只覆盖完整通用查询能力的一部分。改为从技能文件读取 fast_route_description，慢路径继续读取完整 description。评测按最终技能判断，两边选到 general-query 都算同一类。

### 1.7 依赖记忆或需要改写的通用查询不能绕回快路径

**改动**　通用查询直转源码[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/utils/route_llm/RouteLlmPolicy.h#L84)是

```cpp
if (r.withMemory || (a.q4DirectForwardable && !requiresReferenceResolution)) {
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/route_llm/RouteLlmPolicy.h#L92)是

```cpp
if (skill == "general-query" && r.withMemory) return r;
    if (r.withMemory || (a.q4DirectForwardable && !requiresReferenceResolution)) {
```

**改写原因**　依赖记忆的请求需要补充信息。周五同时在 ChannelStart 的额外提参入口排除 general-query。只有单任务、原话可直接下发且不需要补指代或记忆时，通用查询才可快转。

### 1.8 film-tv 只查影视库里的推荐和片名，还能播放和控制播放器

**改动**　film-tv.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/skills/film-tv/SKILL.md#L3)是「仅处理影视内容相关的推荐、搜索和信息查询类意图，包括电影、电视剧、综艺等内容的推荐、片名搜索等，以及播放影视等执行类意图」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/film-tv/SKILL.md#L3)是「仅处理影视数据库支持的电影、电视剧、综艺等内容的推荐和片名搜索，以及播放影视和正在播放内容的具体播放器操作，包括关闭字幕、关闭弹幕、调节音量、跳过片头、切换原声和切换电视台等。」

**改写原因**　“信息查询类意图”容易让模型把剧情、评分、续集都当成影视库检索。同步改了技能概览、正反例和 Talker 能力说明。

### 1.9 剧情、评分和节目表交给慢路径 general-query

**改动**　general-query.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/skills/general-query/SKILL.md#L3)是「处理未指定App/平台的通用信息问答（如时间、天气、周边、列车、航班、新闻资讯等实时信息和通用知识），推荐、写作、攻略制定、总结等内容生成与规划意图」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/general-query/SKILL.md#L3)是「也处理未要求播放或操作的影视知识查询，包括剧情、评分口碑、导演作品、角色、片段、续集和节目表等」

**改写原因**　从 film-tv 排除知识问答后，还要明确由谁接手。“查电影评分”要信息，“按评分推荐一部电影”要选片。

### 1.10 打开腾讯视频和播放电影由不同技能处理

**改动**　gui-control.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/skills/gui-control/SKILL.md#L3)是「订酒店、播放音视频、设定提醒（除吃药提醒外）、查询话费、充值话费、开发票等，以及明确指定App/平台的意图（如在某App内搜索xx）。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/gui-control/SKILL.md#L3)是「打开或切换 App、进入指定 App 或处理 App 本身页面的操作。处理指定 App 内的页面搜索、非影视音视频播放等操作。提到 App 名称时仍按实际操作区分。」

**改写原因**　之前只要提到平台或播放，就可能走 GUI。现在打开 App 归 gui-control，在播放器里播放影视、关字幕或换台归 film-tv。

### 1.11 区分电视机本身和播放器

**改动**　iot-control.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/af5ce10ef26c20f385aae61ab87427371794da87/agents/system_agent_v4/skills/iot-control/SKILL.md#L3)是「电源或已有功能的开启/关闭、音量亮度温度调整」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/iot-control/SKILL.md#L3)是「电源或已有功能的开启/关闭、设备本身的音量、亮度、温度调整（影视播放器音量及字幕、换台等播放控制归 film-tv）」

**改写原因**　“关电视”改变设备状态，“把视频声音调小”改变播放器状态。两个技能都写明边界，减少重复认领。

## 二、12 月 21 日（周一）｜补齐实际请求和派发环节的遗漏

[周五版本 0a2513e](https://gitcode.com/AISF_Blue/SysAgent/commit/0a2513efa0efbb933545801cc2196433aa2ee4f3) → [周一提交 b4f82b3](https://gitcode.com/AISF_Blue/SysAgent/commit/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52)

### 2.1 《一出好戏》问剧情，Q3 却选了 film-tv

**改动**　派发前的源码[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/nodes/channel/ChannelStart.cpp#L669)是

```cpp
auto effectiveDecision = route.decision;
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/nodes/channel/ChannelStart.cpp#L681)是

```cpp
auto effectiveDecision = scopeConflict ? SysAgent::LlmRouteDecision::kNone : route.decision;
```

**改写原因**　Top1 和 Top3 都出现了同一个问题。Talker 写对了剧情介绍，系统却按 Q3 的选择直接发给 film-tv。现在先用 ConflictsWithTransitionTask 检查 TASK 和技能是否明显冲突。冲突时停止快转和补提参，交给慢路径重选。

### 2.2 把“讲了什么”和“剧情介绍”写进影视技能的排除项

**改动**　film-tv.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/film-tv/SKILL.md#L3)是「也不处理单独查询影视评分口碑、剧情解析、导演作品、演员信息、片段、续集或其他影视知识问答。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/skills/film-tv/SKILL.md#L3)是「也不处理单独查询影视评分口碑、剧情介绍或解析（包括“讲了什么”）、导演作品、演员信息、片段、续集或其他影视知识问答。」

**改写原因**　周五的描述已经排除了剧情解析，但模型仍把简单介绍剧情当成影视检索。补入口语表达，并在 counterexamples 里加入“电影《误杀》讲了什么”。

### 2.3 Q3 要看到技能文件中的正反例

**改动**　快路由候选组装源码[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/nodes/channel/ChannelStart.cpp#L245)是

```cpp
{name, skill->description.empty() ? name : skill->description, skill->fastRouteDescription});
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/nodes/channel/ChannelStart.cpp#L250)是

```cpp
{name, skill->description.empty() ? name : skill->description, skill->fastRouteDescription,
    skill->examples, skill->counterexamples});
```

**改写原因**　周五的 1,199 次快路由都收到 film-tv 描述，却没有收到独立正反例。现在 Q3 将正反例拼进候选说明。有专用快路径描述的技能仍只使用该描述，防止把慢查询示例带入快路径。

### 2.4 Talker 读取实际技能的必要条件

**改动**　Talker 的 Prompt 组装源码[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L171)是

```cpp
std::string userContent = "## 系统能力\n"
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L178)保留原有概览，并追加以下内容

```cpp
if (!serviceScope.empty()) userContent += "\n## 服务边界与必要条件\n" + serviceScope;
```

**改写原因**　原来只发固定能力概览，修改 expression_description 不会改变首句模型收到的内容。现在保留概览，再追加按设备筛选后的服务说明。实际请求和日志使用同一份说明。

### 2.5 慢路径也要看到正反例

**改动**　Thinker 业务归属表源码[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/prompt/PromptUtils.cpp#L247)是

```cpp
services.emplace(skill->name, skill->description);
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/prompt/PromptUtils.cpp#L256)是

```cpp
services.emplace(skill->name, RoutingDescription(*skill));
```

**改写原因**　Clear r0003 的 Q3 正确转慢路径，A 通道仍把《误杀》的剧情交给 film-tv。现在本通道和对方通道的业务说明都附带正反例，Coordinator 再选技能时也使用相同写法。

### 2.6 词义参考能纠正“不伤硬”，不能凭空补出《误杀》

**改动**　Talker 输入说明[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L21)是「历史须提供真实名称、数值或选择才能当作事实；不要补造信息。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L20)保留原句并补充「词义参考只能还原用户实际说出的词、别名或错音。它不是对话历史或已知事实。不能从参考的例句或候选中添加用户未指明的片名、歌名、设备、动作等，也不能将它们写入 TASK。纠错后仍不知道“这部片”指哪部时，必须 CLARIFY。」

**改写原因**　Top3 r0060（#3093、3094）能把“不伤硬”还原为“不上映”，但用户和历史都没有说片名。第三条参考出现《误杀》，模型就把它写进了任务。快路由和 Thinker 也补上了参考使用限制。

### 2.7 片名纠错不需要召回个人记忆

**改动**　Q2 Prompt [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L84)是「指代缺失且无更早个人事实线索时答 N，由 q1 表达缺参。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L85)保留原句并补充「还原片名、歌名、别名、错音或使用词义参考均不需要个人记忆。」

**改写原因**　Q2 用于判断是否需要用户过去告知的个人事实。识别公开作品名和修正同音字，无需进入记忆提参。

### 2.8 Q2 不能覆盖已生成的澄清或直答

**改动**　首句结束帧源码[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/nodes/channel/ChannelStart.cpp#L499)是

```cpp
if (needsMemory) {
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/nodes/channel/ChannelStart.cpp#L505)是

```cpp
if (SysAgent::UseMemoryTransition(needsMemory, outputType)) {
```

**改写原因**　全包有 10 次已判澄清或直答却被改成承接，其中 4 次最后走了 Thinker 或记忆直转。Dialogue Top3 r0094 原本在追问“苏打”是否指苏打绿。现在首句播报和结束帧都保留明确的判型，仅承接或判型缺失时允许记忆承接。

### 2.9 授权挑一部和指向某一部要分开

**改动**　Talker 对象检查[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L27)是「榜单、排名、第一个、最近很火、我的片单等唯一条件给出即为明确，不追问“哪一部/哪个”」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/transition/TransitionAssessor.cpp#L28)是「明确授权按榜单、排名或偏好代选时无需片名。指向特定作品时，须有可定位的对象或唯一可用的列表，“最近很火的那部”本身不能确定是哪部」

**改写原因**　“挑一部热门电影”允许系统代选。“最近很火的那部电影有没有续集”需要先确认用户说的是哪一部。

### 2.10 查天气缺地点时，Q1 和 Talker 都应问城市

**改动**　Q1 示例[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L81)是「帮我查一下明天的天气 → N（条件足够，答案待查询）」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L82)是「帮我查一下明天的天气 → Y（无可用地点时问城市），查深圳明天的天气 → N」

**改写原因**　旧例默认有地点，Talker 却要求城市明确。现在有可用地点就查，确实没有再追问。

### 2.11 只有一台摄像头时不问编号

**改动**　Q1 示例[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L81)是「把摄像头往左调一点 → Y（没说是哪个摄像头）」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L82)是「把摄像头往左调一点 → N（只有一个可用摄像头时），多台摄像头中未选定一台 → Y」

**改写原因**　旧例与 Talker 的设备规则相反。现在只有已知存在多个候选、且必须确定其中一台时才追问。

### 2.12 播放歌曲无需用户指定 App

**改动**　gui-control.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/gui-control/SKILL.md#L3)是「处理指定 App 内的页面搜索、非影视音视频播放等操作。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/skills/gui-control/SKILL.md#L3)是「处理指定 App 内的页面搜索。播放歌曲、音乐等非影视音视频也由本技能执行，无需指定 App。」

**改写原因**　Top3 有 8 条音乐播放误入 film-tv。播放歌曲交给可用的 gui-control，只推荐歌曲或查询歌曲资料交 general-query。快路由不提供 gui-control，遇到放歌应选 other。

### 2.13 换到某个频道和查节目表要分开

**改动**　Q3 Prompt [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L96)是「影视内容推荐、片名搜索、播放和播放器操作按 film-tv 描述判断。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/route_llm/RouteLlmAssessor.cpp#L98)保留原句并补充「先核对用户要的结果。按评分选片、播放影片、换到某个频道属于影视服务。查评分、问某部片讲了什么、要剧情简介或查节目表选 other。切换电视频道不属于设备控制。推荐歌曲、播放歌曲都选 other。」

**改写原因**　Top3 有 3 条换台任务误进 iot-control。现在先看用户要改变播放内容、查询信息，还是控制设备。

### 2.14 “退出播放并换台”不能整句被拒答

**改动**　refuse-answer 预匹配配置[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/refuse-answer/SKILL.md#L7)是

```yaml
match_patterns: [".*(退出|停止).*播放.*"]
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/skills/refuse-answer/SKILL.md#L7)是

```yaml
match_patterns: []
```

**改写原因**　Clear r0120 要先退出电视剧再切换到 CCTV-13。旧正则拦住整句，后面没有任何模型调用。移除这条正则后，单独停止播放和组合换台请求都进入正常分路。

### 2.15 提参时不能把“播放《消失的她》”缩成片名

**改动**　film-tv 提参 Prompt [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/utils/fast_path/FastPathRescue.h#L89)是「输出为一条自然语言查询文本，不改成操作指令，不需要编号。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/utils/fast_path/FastPathRescue.h#L87)是「你是影视任务整理器。保留原动作、对象和限定条件，区分推荐、片名搜索、播放与播放器控制。」

**改写原因**　Top3 r0009（#2959、2961、2962）选对了技能，入队参数却只剩“消失的她”。现在影视单独使用操作模板，记忆和指代提参均可核对 Talker 的 TASK。全包 16 次额外提参都是 film-tv。

### 2.16 慢路径不再把兜底标记当作可执行技能

**改动**　通道加载源码[原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/nodes/base_node/Channel.cpp#L55)是

```cpp
auto skills = LoadChannelSkills(ctx.deviceCategory);
```

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/nodes/base_node/Channel.cpp#L55)是

```cpp
auto skills = LoadChannelSkills(ctx.deviceCategory);
RemoveExcludedSkills(nodeName_, skills);
```

**改写原因**　Top3 的 r0039、r0086、r0090、r0097、r0115 都出现 A 和 C 同时选兜底，执行端又同时过滤，最后没有任务。现在候选生成时就排除这些标记，执行端继续保留过滤。

### 2.17 A 通道不再把所有音视频播放都推给另一方

**改动**　fallback-a.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/fallback-a/SKILL.md#L3)是「处理所有不属于本通道内其他 skill 的意图，如操控类（家电设备操控）和执行类意图（导航、打车、外卖、购物、订机票高铁票、订酒店、播放音视频、查询充值话费），以及明确指定App/平台的操作意图（在App内搜索xx）。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/skills/fallback-a/SKILL.md#L3)是「内部兼容标记，不承办业务。本通道没有可执行的目标时，skills 和 tasks 均返回空数组。」

**改写原因**　旧例里的“播放音视频”覆盖了 A 通道自己的影视播放和换台职责。r0115 已经被理解为换台，A 仍选了 fallback-a。

### 2.18 C 通道不再把查询和推荐认领为兜底任务

**改动**　fallback-c.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/fallback-c/SKILL.md#L3)是「处理所有不属于本通道内其他 skill 的意图，如未指定App/平台的查询类意图（查询、搜索、推荐）、健康执行类意图（挂号、吃药提醒、健康档案操作等）。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/skills/fallback-c/SKILL.md#L3)是「内部兼容标记，不承办业务。本通道没有可执行的目标时，skills 和 tasks 均返回空数组。」

**改写原因**　如果全部目标归另一方，本通道保留真实目标数，返回空任务即可。这样下游不会再收到一项无法执行的伪任务。

### 2.19 慢路径不再要求选择候选名单之外的 no_skill

**改动**　general-query.description [原本](https://gitcode.com/AISF_Blue/SysAgent/blob/0a2513efa0efbb933545801cc2196433aa2ee4f3/agents/system_agent_v4/skills/general-query/SKILL.md#L3)是「纯寒暄、情感互动、历史已答、可直接解释的稳定概念和简单创作交给 no_skill。」

[现在](https://gitcode.com/AISF_Blue/SysAgent/blob/b4f82b3c39d0f0252dc2fe1e4042324dfb79ce52/agents/system_agent_v4/skills/general-query/SKILL.md#L3)是「纯寒暄、情感互动、历史已答、稳定概念直答和简单创作无需为其创建任务。」

**改写原因**　no_skill 只在快路由有效。慢路径先生成本通道的 tasks，再按顺序去重得到 skills。C 通道有 26 次输出名单外的名字，A 有 4 次、C 有 22 次两字段不一致。次数有重叠，无法全归因于这一句。

## 附录 A　《一出好戏》在四种输入下走了哪条路

以下数据来自周五版本的实验包 `results-20261218_170836_139375.zip`。共核对 1,200 条运行记录及 2,766 次分路和提参请求。文中的 # 编号对应 `model_requests.jsonl` 行号。

原话是“一出好戏，那个，大概说了个啥呀？” 用户想了解剧情。片名已给出，应承接并交给 `general-query`。

| 实验输入 | Q3 选什么 | Talker 写出的任务 | 后续发生了什么 | 最终技能 |
|---|---|---|---|---|
| Raw 原句 | other | 查询《一出好戏》的剧情简介 | Thinker A 选通用查询 | general-query ✓ |
| Clear 清晰句 | other | 查询黄渤执导并出演的电影《一出好戏》的剧情 | 进入 Thinker | general-query ✓ |
| SceneLex Top1 | film-tv | 查询电影《一出好戏》（黄渤主演）的剧情简介 | 直接派发，没调用 Thinker | film-tv × |
| SceneLex Top3 | film-tv | 电影《一出好戏》的剧情介绍 | 直接派发，没调用 Thinker | film-tv × |

四组都是 Q4=N，表示用户原话不能直接当参数。原机制允许使用 Talker 改写的 TASK。Q3 没看过 TASK，包装参数时又只检查格式和指代，所以“电影《一出好戏》的剧情介绍”也能成为 film-tv 的合法参数。**Top1 已经选错，错误从 Q3 开始。** 日志无法区分词条内容、注入格式、末尾提醒和模型波动各自的影响。

本次改后，沿用这份 Q3 和 TASK，系统会停止快转，交给 Thinker 重新选。Thinker 仍有选错的可能。例如 Clear 的 r0003 问《误杀》剧情，Q3 已正确选 other，A 通道却选了 film-tv。因此慢路径也需要看到明确的正反例。

## 附录 B　为什么周五改了，Top3 看起来仍是 50.8%

两次展示都是 61/120。旧表曾按首句输出计分，新包读的是实验 Excel 的标签。Excel 与 12 月 18 日定稿 CSV 在 r0049、r0052、r0068、r0080、r0081、r0083 上有差异。统一使用定稿标签和最终分路后，12 月 16 日是 61/120，12 月 18 日是 **62/120（51.7%）**。37 条预测变了，11 条改对、10 条改错、16 条由一种错误变成另一种错误。

分路按拒答、澄清、直答、承接四类判断，承接还要选对技能。下面把 12 月 18 日 SceneLex Top3 剩下的 58 条错误按最先出错的环节归类，每题只算一次。

| 首个错误 | 条数 | 具体表现 |
|---|---:|---|
| 首轮动作 | 28 | 14 条多问，11 条该问没问，2 条该直答却承接，1 条该承接却直答 |
| 承接正确，快路径选错技能 | 22 | 11 条通用查询、8 条音乐播放、3 条换台 |
| 承接正确，慢路径没有派发 | 5 | 两边都选了会被过滤的兜底技能 |
| 承接正确，慢路径选错技能 | 3 | r0106、r0107、r0118 |
| 合计 | 58 | 这是错误发生的位置，不能直接解释为某段提示词导致的比例 |

## 附录 C　周一这版验证到了哪一步

把周五的 Q3 和 TASK 固定，直接调用本次新增的派发检查。只取 Top3 中首轮正确承接、且快路径已选技能的 74 条。没有重新调用模型。

| 原记录 | 条数 | 新检查转交慢路径 | 仍保留快路径 |
|---|---:|---:|---:|
| 通用查询误进 film-tv | 11 | 8 | 3 |
| 音乐播放误进 film-tv | 8 | 7 | 1 |
| 换台误进 iot-control | 3 | 2 | 1 |
| 原来正确的影视任务 | 52 | 0 | 52 |

**22 条错派中有 17 条会停止快转，52 条原本正确的请求没有被拦截。** 这 52 条全是影视任务，不能据此推断其他业务的误拦率。剩余 5 条分别是 r0020 询问片名来源、r0049 和 r0068 搜索角色片段、r0098 只写了版本线索、r0116 只写“打开 CGTN”。这些表达没有触发当前的有限检查。片段检索与实际播放尤其容易混淆，本次没有按片名、频道名或题号写特例。

**离线回归**　仓库的 `python3 tests/route_prefix/run_tests.py` 已通过，覆盖生产路由控制流与 22 组专项测试。新增用例让 Q3 返回 film-tv、Q4=N，Talker 返回“电影《一出好戏》的剧情介绍”，检查结果为未快转。另有 Q2 与澄清、直答冲突，带记忆的 general-query 转慢路径，影视提参、正反例组装和预匹配等检查。

**测试口径**　原有部分用例仍要求 Q2 覆盖澄清，或让带记忆的 general-query 快转。本次按约定更新，并用 film-tv 保留记忆提参成功、失败和取消的覆盖。另将日志重建顺序的断言对齐现有的正文、TYPE、TASK 格式，家电习惯的文案断言对齐基线已更新的技能描述。这两处没有改线上日志格式或家电查询能力。

**尚未验证**　离线测试使用模拟的外部服务。没有重跑模型、修改评测标签或部署服务。慢路径能否改对这 17 条、首轮误澄清是否减少，以及增加说明和示例后的耗时变化，都要通过新一轮实测判断。
