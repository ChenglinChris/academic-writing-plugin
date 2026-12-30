# Academic Writing Plugin（顶刊短评写作套件）

这是一个面向 *Nature* / *Science* 正刊及旗舰子刊（如 *Nature Machine Intelligence*、*Nature Human Behaviour*、*Nature Medicine*、*Nature Methods*、*Nature Computational Science*）短篇稿件（Correspondence、Comment、World View、Policy Forum）的个人学术写作插件套件。

## 包含内容

- `skills/nature-short-piece/SKILL.md`：核心写作方法论与七步执行准则（提炼自三篇 *NMI* Correspondence / Comment 的多轮精修实践）。
- `skills/nature-short-piece/references/benchmark-patterns.md`：已核验的顶刊同类型范文库、*NMI* 栏目体裁速查表与高通过率标题公式。
- `skills/nature-short-piece/references/jargon-and-precision.md`：学术黑话 → 通俗 *Nature* 英语对照表、用词/指代精度核查清单与段落/结尾自检门禁。
- `skills/nature-short-piece/references/figure-and-overleaf.md`：3 秒可读的极简 `Fig. 1` 概念图设计规范、外部画图 Prompt 模板（GPT / Codex），以及 Overleaf `Reviewing` 模式协作与审校清单。

## 为什么采用渐进式 Skill，而不是 `rules/AGENTS.md`？

本插件**刻意不包含**常驻注入的 `rules/AGENTS.md`：

- 在日常写代码、调试或非学术对话中，只有 `nature-short-piece` 的简短描述处于可见状态，**几乎零上下文开销**，不会挤占规则预算或干扰无关任务。
- 一旦进入顶刊短评写作、改稿、去黑话、画 `Fig. 1` 或处理合作者 Comments 的场景，Agent 会按需加载 `SKILL.md` 并在需要时再读取对应的 `references/` 子文件。

## 与 `revise-paper` 的分工

你原有的独立 Git Skill `~/.gemini/config/skills/revise-paper/` **保持原位未动**（避免现有 Overleaf 提示词中的绝对路径失效）。两者职责互补：

- **`nature-short-piece`（本插件）**：负责**顶刊立意深度、范文对标、标题/开篇/结尾、段落唯一目的与去重叠、去黑话、极简概念图 `Fig. 1` 与 Overleaf 协作标准**。
- **`revise-paper`（现有 Skill）**：负责**通用论文 LaTeX 工程规范、交叉引用、BibTeX 卫生、语法拼写校对与 PDF 编译审查**。

## 如何使用与扩展

- **自动触发**：在任意会话中提到撰写、诊断、升级或精修 *Nature* / *Science* / *NMI* 等旗舰刊短评时，Agent 会自动激活 `nature-short-piece`。
- **手动触发**：在输入框直接输入 `/nature-short-piece`。
- **后续扩展**：可以在此插件目录下继续添加新的 Skill（例如通用期刊 Full Paper 结构审稿）、`agents/`（例如模拟 *NMI* 编辑/审稿人的自定义子代理）或 `assets/logo.svg` 图标；跨电脑迁移时直接复制整个 `academic-writing/` 目录即可。
