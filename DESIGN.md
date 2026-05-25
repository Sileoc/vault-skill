# Core Skills 设计文档

> 目标：明确**这三个 skill 是什么、做什么、不做什么**。所有 packaging（marketplace、template、reconcile）先搁置。这份文档说清后，能直接用来 review / 实现 / 测试。

---

## 1. Goal

在 PARA-organized markdown vault 上提供三个最小可用的 LLM 工作流：**写入**、**读出**、**自检**。所有写入走 propose-and-accept，AI 不擅自动手。

灵感来自 Karpathy 的 LLM Wiki 想法："The owner sources, explores, and asks. The LLM does the bookkeeping."

## 2. 共享前提：The Rule

> **AI proposes, human accepts. Always.**

每个 skill 都遵守。AI 可以**读**任何文件并引用，但任何**写**操作（新建文件、改 INDEX.md、追加 timeline、改 compiled-truth）都必须先呈现 diff，等用户明确说"accept"才执行。"嗯"、"好的"、"挺有意思"——都不算 accept。

## 3. Vault 契约（所有 skill 共享假设）

任何在 vault 里跑的 skill 都假设以下结构：

```
<vault-root>/
├── .brain/              ← marker：skill 通过 walk cwd up 找到这个目录定位 vault root
├── SCHEMA.md            ← 协议本身（页面类型、文档格式、capture/query/lint 规则）
├── INDEX.md             ← 一行简介每个页面的目录
├── CLAUDE.md            ← session-start 加载顺序
├── memory/
│   ├── user.md          ← owner 是谁、当前焦点
│   └── preferences.md   ← 偏好
└── 00-Inbox/ 01-Projects/ 02-Areas/ 03-Resources/ 04-Archive/
```

**关键文件的角色**：
- `INDEX.md` —— 总览。query 进入点；capture 决定"是否已有页面"的依据。
- `SCHEMA.md` —— 协议参考。skill 自己不重述协议，而是引用 SCHEMA.md。
- `memory/*.md` —— owner 上下文。skill 在回答/起草时引用。

**文档基本格式（compiled-truth + timeline）**：

```markdown
# Topic
当前最佳总结。可覆盖。

---

## Timeline
- YYYY-MM-DD | source — what happened
- YYYY-MM-DD | decision — earlier event
```

例外：`00-Inbox/*` 和 `02-Areas/Journal/Daily/*` 是 one-shot 文件，不用这个格式。

---

## 4. Skill: `brain-broadcast` —— 写入 + 反传

替代原 `brain-broadcast`。两个动作合在一个 skill 里：(1) 主写入，(2) 扫引用图把变化反传到下游页面。

### 触发
Owner 显式说：`file this` / `remember Z` / `I read X` / `I decided Y` / `save this`。

**不触发**的信号：单纯的事实陈述、感叹、闲聊。AI 必须等到 owner 明确表达"要存下来"。

### Part 1 — 主写入

1. **Owner sources** —— 提供内容。
2. **AI drafts** —— 在回复里呈现：
   - **目标页面路径**（已存在的，或建议的新路径）
   - **精确 diff**：
     - 若更新 compiled-truth：新的顶部段（**替换**旧的）
     - 若追加 timeline：新一行，格式 `YYYY-MM-DD | <source-label> — <内容>`
   - **若新建页面**：同时呈现要追加到 INDEX.md 的那一行
3. **Owner reviews** —— accept / revise / reject.
4. **AI writes** —— 只有在显式 accept 后才动文件。

### 决定"存哪里"
先看 INDEX.md：
- 已有页面 → 提议更新它
- 知识散落多页 → 选择：分别更新 / 新建一个 compiled summary 取代它们（要让 owner 选）
- 完全没有 → 提议新页面，选 PARA 文件夹：
  - `00-Inbox/` 临时/未分类
  - `01-Projects/` 有结束态的承诺
  - `02-Areas/` 持续维护的标准
  - `03-Resources/` 主题参考
  - `04-Archive/` 完成或冬眠
  - `memory/` owner 身份/偏好

### Part 2 — Broadcast（反传）

主写入**落盘后**、回复 owner 前，做一次依赖扫描。

#### 何时反传

| 变更类型 | 反传? |
|---|---|
| 重命名/移动页面 | **要** |
| Compiled-truth 整段替换 | **要** |
| 新建页面 | 不需要（只要确认 INDEX.md 已加） |
| 追加 timeline | 不需要（历史是 append-only） |
| 格式修正 | 不需要 |

#### 扫引用图

1. **Wikilinks**：grep `[[<page-name>]]` 跨所有 `.md`（重命名要查旧名）
2. **Citations**：grep `(per <path/to/page.md>)`
3. **Keywords**（可选，模糊）：若替换了具体事实（如 "Google" → "Anthropic"），grep 旧关键词，命中作为**候选**呈给 owner 判断

#### 提议 follow-ups

每条命中**单独**走 propose-accept：

```
broadcast: 3 个下游页面可能需要更新：
  - 02-Areas/career.md       — 引用了旧事实 "works at Google"
  - 03-Resources/employer.md — 链接到已重命名的页面
  - 01-Projects/foo.md       — 模糊命中 "Google" (要审查吗？)
[逐项提出 diff]
```

owner 一项一项 accept / skip / reject。

#### 命中为零时
明确告诉 owner：`broadcast: no downstream references found`。**不要静默**——反传是否发生过对 owner 重要。

### 不做
- 不在 owner 没明说时擅自写入
- 不静默更新 INDEX.md
- 不跳过反传扫描（哪怕你"觉得"没有引用，也要扫一遍并报空）
- 不一次性 apply 所有 follow-ups（每个独立 accept）

### Source 标签词汇表
`source` / `meeting` / `decision` / `read` / `note` / `inbox` / `init`

---

## 5. Skill: `brain-query` —— 读出

### 触发
Owner 问 "what do I know about X" 类问题：`what do I know about X` / `have we discussed X` / `what's our position on X` / `find anything about X`。

### 流程
1. **Consult INDEX.md** —— 先看目录，不要直接 grep 文件系统。
2. **Drill into relevant pages** —— 先读顶部 compiled-truth 段，再决定是否读 timeline。
3. **Answer with citations** —— 每个事实带 `(per <path/to/page.md>)`，owner 可以点过去。
4. **Note fragmentation** —— 若知识散落多页且没有 compiled summary，明确说出来。
5. **Optional: propose compilation** —— 若 fragmented，可问 owner："要不要我提议一个合并页？" 若同意，**切到 broadcast 流程**。

### 读什么 / 不读什么
- **先读**：`INDEX.md`，再读它指向的页面
- **小心读**：`SCHEMA.md`（协议问题）、`memory/*`（owner 身份）
- **跳过除非被问**：`PROGRESS.md` / `TASK.md` / `STATUS.md`（vault 自己的项目文档，不是知识）
- **低信任**：`00-Inbox/*`（可能已被后续 compiled 页面取代）

### 回答格式
```
<compiled answer>
(per memory/user.md, 03-Resources/topic.md)
<可选：最近一条相关 timeline 事件 + 日期>
<可选：fragmentation 提示 + 是否要 propose compile>
```

### 不做
- 不从前几轮对话记忆回答 —— 永远读 vault 文件
- 不在回答中写入 —— 读 = read-only
- 不编造 —— 没有就说"vault 里还没有关于 X 的内容；想 broadcast 吗？"

---

## 6. Skill: `brain-lint` —— 自检

### 触发
Owner 说 `lint the brain` / `check the vault` / `find broken links` 类。

### 工作方式
**这一个 skill 自带脚本**（其他两个纯 SKILL.md）。SKILL.md 教 AI 跑这个脚本并解读输出。

**脚本职责**（约 100 行 Python，无外部依赖）：
```
1. 从 cwd 向上找 .brain/ 定位 vault 根
2. 扫所有 PARA + memory 目录下的 .md 文件
3. 解析 INDEX.md 的引用
4. 输出四类问题：
   - orphans     —— 文件在磁盘上，INDEX.md 没列
   - stale       —— INDEX.md 列了，磁盘上不存在
   - format      —— 该是 compiled-truth + timeline 的页面，少 --- 或 ## Timeline
   - broken-link —— [[wikilink]] 指向不存在的页面
5. 退出码：有问题非零，无问题零
```

**脚本不修任何东西**。

### SKILL.md 后续
脚本退出后，SKILL.md 指示 AI：
- 按类别分组结果
- 每类给出一个 *提议* 修复（不执行）：
  - orphans → 提议加 INDEX.md 一行（需要 owner 确认 summary）
  - stale → 提议从 INDEX 删除该行，或定位文件
  - format → 提议补 `---` / `## Timeline`
  - broken-link → 提议创建目标页，或修改链接
- 切到 broadcast 流程让 owner 逐项 accept

### 不做
- 不自动修
- 不静默重写 INDEX.md
- 不下判断说"orphan 一定是垃圾"——可能只是用户还没来得及加 INDEX

### One-shot 豁免
`00-Inbox/*` 和 `02-Areas/Journal/Daily/*` 在 lint 中：
- **不算 orphan**（这类文件本来就不要求进 INDEX）
- **不查 format**（它们不是 compiled-truth + timeline 格式）
- 仍查 broken-link

---

## 7. Skill 之间的协作

```
query ─── 发现 fragmentation ───→ 提议切到 broadcast
lint  ─── 报告 orphan/format issue ──→ 通过 broadcast 流程修复
broadcast ─── 是写入 + 反传路径 ───→ query/lint 的修复建议都走它
```

三个 skill 都依赖同样的 `.brain/` marker + SCHEMA.md 协议。没有跨 skill 状态（没有 lock 文件、没有缓存）。

---

## 8. 不在范围内（防爆炸）

明确**不做**的事：

- ❌ 自动捕获（无 trigger 就存东西）
- ❌ 后台 daemon / cron / 持续监听
- ❌ 跨 vault 同步、迁移、reconcile
- ❌ Vector index / 全文搜索引擎
- ❌ 多人协作 / 权限模型
- ❌ Markdown 到其他格式的导出
- ❌ Skill 之间的复杂消息传递（除了"建议切换"）

---

## 9. 验收标准（先跑起来的最小测试）

在一个全新 vault（`.brain/` + `SCHEMA.md` + `INDEX.md` + 空 PARA 目录）里：

1. **broadcast 主写入验证**：
   - 说 "remember that I prefer rust for systems work"
   - AI 应提议在 `memory/preferences.md` 加一段 + INDEX 一行
   - 接受后文件确实被改
   - 反传扫描应报 `no downstream references found`（全新 vault）

2. **broadcast 反传验证**：
   - 先 capture 一条 "I work at Google" 进 `memory/user.md`
   - 再建一个 `02-Areas/career.md` compiled-truth 段提到 "Google"
   - 然后说 "update memory/user.md to say Anthropic"
   - AI 主写入后应扫到 `02-Areas/career.md` 命中 "Google"
   - 提议 follow-up diff 更新 career.md
   - owner accept 后 career.md 也被改

3. **query 验证**：
   - 在 broadcast 验证之后问 "what do I know about rust"
   - AI 应引用 `memory/preferences.md` 回答

4. **lint 验证**：
   - 手动建一个 `01-Projects/orphan.md`（不更新 INDEX）
   - 跑 lint
   - 应报告 1 个 orphan，提议 INDEX 加一行
   - 拒绝后文件不变；接受后被加入 INDEX

通过这四条 = MVP 跑通。

---

## 待确认的开放问题

1. **触发词够不够？** 上面列的"file this" / "what do I know about X" / "lint the brain" 三组够 cover 日常说话方式吗，需要加哪些？
2. **source 标签词汇表**（`source`/`meeting`/`decision`/...）够用吗？要不要加？
3. **PARA 文件夹默认就这 5 个**（00-Inbox + 01-04），还是要加（比如 `05-People/`）？
4. **memory/ 默认就 user.md + preferences.md 两个**，还是要加更多？
