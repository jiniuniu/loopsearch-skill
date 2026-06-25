---
name: loopsearch
description: Loop-engineering product research using Claude's native web search only (no Reddit/Exa API needed). Iteratively adjusts search keywords based on what each round returns, converging when no new pain points appear. Triggered when user says "/loopsearch", "循环调研 XX", "loop research [product]", or pastes a product name.
---

# /loopsearch — 循环式选品调研(纯原生 web search)

用 Claude 自带的 `web_search` 能力,对一个跨境选品做**探索式痛点调研**。

和固定脚本不同:这是一个**循环**。每搜一轮,你会看结果、判断这个方向还有没有油水、决定下一个关键词搜什么,直到几乎搜不出新痛点为止(收敛即停)。

> 这个 skill 只依赖 Claude 原生的 web search,**不需要 Reddit / Exa 的 API key**。这是它和 `whattosell` 的关键区别。

## 目标(可验证)

给一个产品名(如 "wood car air freshener"),回答:

- 真实买家在抱怨什么?
- 哪些问题没被解决?
- 有没有可做的机会?

**停止目标 = 收敛**:当连续两轮搜索几乎搜不出新的痛点声明时,停止。配合硬刹车(预算上限 + 无进展检测)。

## 工具

只用一个工具:**`web_search`**(Claude 原生)。不需要任何脚本或 API key。

如果环境里 web search 不可用,直接告诉用户:这个 skill 需要开启 web search,请在 `/loopsearch` 前确认已启用。

## 记忆:state.md

整个循环的记忆放在一个 Markdown 文件里,而不是脑子里(模型会忘,文件不会)。

```bash
mkdir -p ~/.claude/data/loopsearch/<slug>
```

在 `~/.claude/data/loopsearch/<slug>/state.md` 里维护三张表。**每搜完一轮就更新它,这是循环做决策的唯一依据。**

### 表 A — 痛点声明(claims)

这是核心。每一行是一个**被归并后的痛点**,不是原始网页。不同表述("气味散得快"/"一周就没味了"/"不持久")归并成同一行,`提及域名` 累加。

| ID | 痛点声明(一句话) | 维度 | 提及的独立域名数 | 首次出现轮次 |
|----|------------------|------|----------------|------------|
| c1 | 气味在夏季高温车内一周左右就散光 | durability | 3 | 1 |

**关键规则:`提及的独立域名数` 必须按"互不相同的域名"算,不能按 URL 算。** 同一个站的 5 个页面重复同一句抱怨,只算 1 个独立信号。这是全网搜索特有的坑——一个弱痛点会被同站多页伪装成强痛点。

### 表 B — 搜索日志(rounds)

| 轮次 | 关键词 | 结果数 | 新增 claim | 新增域名率 | 决策(下一步) |
|------|--------|--------|-----------|----------|--------------|
| 1 | wood car air freshener problem | 8 | 3 | 高 | 深挖 summer heat |

### 表 C — 已见域名 / 已试关键词

- **已见域名**:reddit.com, amazon.com, ...(用来算"新增域名率")
- **已试关键词**:wood car air freshener problem, ...(避免重复搜)

### 表 D — 来源(sources)

**每条 claim 背后的真实出处要存下来,不能只留域名。** 报告里的引用就从这张表来。每搜到一条能支撑 claim 的结果,就在这里记一行:claim 的 ID、真实 URL、那句英文原话、出现轮次。

| claim | url | 代表性原话(英文原文) | 轮次 |
|-------|-----|----------------------|------|
| c1 | https://makemyfreshener.com/... | "the wood bar had no smell from it after over a week" | 1 |

**为什么单独存:** 表 A 只放归并后的一句话痛点(给人看结论),表 D 放可追溯的原始证据(给人核实)。一条 claim 可以对应多行来源——这正是"独立域名数"那个可信度信号的底层数据。

## Step 1 — 解析产品名 + 建状态

输入通常是一个产品名或 Amazon 标题。剥掉营销词(Pro / Premium / Starter Kit / Odor Eliminator 等),提炼:

- 核心品类 → `slug`(小写,连字符)
- 关键差异属性(材质、用途、形态)

例:
```
输入: "Drift Car Air Freshener - Wood - Teak Scent Starter Kit"
→ slug: wood-car-air-freshener
→ 搜索基词: "wood car air freshener"
```

然后建数据目录,初始化 `state.md`(三张空表 + 预算行):

```
预算: searches_used=0, searches_max=12
```

## Step 2 — 第一轮搜索

生成第一个查询。从最直接的"问题信号"开始,例如:
- `<product> problem`
- `<product> doesn't last` / `<product> worth it`

用 `web_search` 搜。拿到结果后:

1. 逐条读**标题 + 摘要文本**(不需要点进去)。
2. 从文本里抽取痛点,归并进表 A(新痛点新建一行;已有痛点累加独立域名)。
3. **每条支撑某个 claim 的结果,在表 D 记一行:claim ID + 真实 URL + 英文原话 + 本轮轮次。**这是报告引用的唯一来源,别让 URL 丢了。
4. 把本轮关键词、结果数、新增 claim 数、新增域名率写进表 B。
5. 更新表 C 的已见域名 / 已试关键词。

**抽取痛点时只收"真实买家抱怨 / 未满足需求"**,例如:
- "I wish it had…" / "the only thing missing is…"
- "switched from X because…" / "stopped using because…"
- "made my own…" / "DIY"(用户自己做 = 市场有缺口)
- "doesn't last / breaks / feels cheap / too small"

跳过纯炫耀帖、广告页、没有抱怨实质的内容。

## Step 3 — 循环:反馈 → 调整关键词

这是 skill 的核心。**每搜完一轮,按本轮信号决定下一个关键词**,而不是执行一个预定清单。

先算本轮三个信号(全部从 state.md 算得):

- **声明新增率** = 本轮新增 claim 数 ÷ 本轮结果数 → 这轮带来了多少没见过的痛点
- **域名新增率** = 本轮新域名数 ÷ 本轮结果数 → 是不是在原地刷同几个站
- **信号强度** = 某条 claim 的"独立域名数"→ 跨域名越多越可信

然后按下表选下一步动作:

```
┌─ 声明新增率高,且这方向还在出新痛点
│     → 深挖:从本轮 claim 的「用户原话」里提名词/形容词,
│        生成更具体的下一个 query。
│        例:结果里反复出现 "summer heat" → 下一轮搜 "...summer heat"
│
├─ 域名新增率低(翻来覆去都是搜过的站)
│     → 换角度:从 problem 类切到 DIY / alternative / comparison /
│        "made my own" / "vs" 类的词根。
│
├─ 域名新增率高 但 声明新增率低(搜到新站却没新痛点)
│     → 收紧:加限定词,或退回已知富矿方向。
│
└─ 触发停止条件(见 Step 4)
      → 停,产出报告。
```

**「从用户原话提取新词」是这个循环的灵魂。** 不要凭空想下一个关键词——要从刚搜到的结果文本里捡。每一轮的结果喂养下一轮的关键词,像滚雪球。

每轮之间自然停顿(web search 本身有节流)。

## Step 4 — 停止条件

**软目标(收敛)**:
- **滑动窗口边际收益** = 最近 **2 轮**的"新增 claim 数"之和。当它 **≤ 1** → 收敛,停止。
- 用 2 轮窗口而非单轮:防止某个烂关键词偶然归零造成"假收敛"。

**硬刹车(必须有,防 token 焚化炉)**:
- 预算上限:`searches_used >= searches_max`(默认 12)→ 无条件停。
- 无进展检测:连续 **3 轮**"域名新增率 < 0.2" → 强制停(防边际收益没归零但已在原地打转)。

**放弃条件**:如果搜了 5 轮,表 A 里高价值 claim 仍 < 3 条且结果持续跑题(>80% 不相关)→ 这个品没有可挖信号。不要硬写报告,告诉用户"没找到足够信号"。

## Step 5 — 产出报告

停止后,把 state.md 沉淀成一份给卖家看的报告(Markdown),写到:

```
./reports/<slug>.md
```

(放在当前工作目录的 `reports/` 下,方便用户直接看;如果 skill 被安装到 ~/.claude 下且用户希望集中管理,可改为 `~/.claude/data/loopsearch/<slug>/report.md`。)

报告要**极简**:一句话总结 + 痛点罗列(每条带原话和来源 URL)+ 核心机会 + 风险。不要在正文里铺陈逐轮关键词表和搜索日志——那些留在 state.md,正文末尾用一个折叠块带过即可。

报告结构:

```markdown
# 选品调研:<产品名>

## 一句话总结
<这个品类对卖家的核心机会 / 是否值得做,一句话讲完>

## 痛点
<按独立域名数(可信度)从高到低罗列。每条:一句话痛点 —— 英文原话 —— 来源 URL。
URL 从表 D 取真实链接,不要只写域名;一条痛点多来源就都列上。>

- **<一句话痛点>**(独立域名数 N)
  > "<英文原话,不要翻译>"
  来源:<url1>、<url2>

- **<下一条痛点>**(独立域名数 N)
  > "<英文原话>"
  来源:<url>

## 核心机会
<把分散痛点串成的商业机会,1-3 条>

## 风险 / 反证
<循环在"换角度验证"那步带回来的反面信号 + 需进一步核实的点(附原话和来源 URL)>

<details>
<summary>搜索日志(N 轮,第 X 轮收敛)</summary>

<表 B 原样附上,让想复盘的读者能看到关键词怎么一步步拐弯。>

</details>
```

**报告语言用简体中文,但代表性原话(evidence)保留英文原文,不要翻译。来源一律用表 D 里的真实 URL。**

## Step 6 — 收尾

告诉用户:
- 报告路径
- 循环实际走了几轮、在第几轮收敛、省下多少次搜索(searches_max - searches_used)
- 已验证的 top 痛点 + 核心机会一句话

## 节流 / 成本

- 每轮之间自然停顿。
- 默认 `searches_max=12`;用户可在调用时覆盖,如 `/loopsearch wood car air freshener max=8`。
- 倾向手动启动并盯着跑,不要让它无人值守整夜跑。预算是架构的一部分。
