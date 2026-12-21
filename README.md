# job-hunter-shield · 求职避雷与简历制作 Skill

<p align="center">
  <img src="assets/hero.jpg" width="360" alt="找工作…好累">
</p>

> 天下人苦于招聘，那我们就一起把它改一点。

一个给求职者的 AI Agent Skill：**帮你写出诚实且高转化的简历，并在整条求职链路里系统性避开招聘陷阱。**
面向在校生、应届生、零经验转行者，也面向所有被招聘信息差坑过的人。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Issues](https://img.shields.io/badge/补充案例-Welcome-orange.svg)](https://github.com/zhanglove2003/job-hunter-shield/issues/new/choose)

---

## 这个 Skill 能做什么

| 模式 | 适用场景 | 你会拿到什么 |
|---|---|---|
| **① 修改 / 制作简历** | 写简历、改简历、按岗位定制、实习简历、防造假审计 | 单页结构化简历 + 业务语言改写 + 训练营痕迹体检 + 提交前检查清单 |
| **② JD 潜台词翻译与避雷审查** | 看不懂 JD / HR 话术、拿到 Offer 或劳动合同、怀疑是骗局 | 红黄绿风险评级 + 真实薪资折算 + 触发的坑 + 可直接复制发给 HR 的反问话术 |
| **③ 浏览器自动化找工作与排雷** | 让 Agent 直接开浏览器读 BOSS直聘、按安全口径筛选、查工商信息 | 逐条岗位的评级、真实薪资、工商核查摘要与反问话术 |

### 内置的核心资产

- **简历 Playbook**：锁定方向 → 排版红线（单栏、1 页、无进度条）→ 五段式结构 → 零经验真项目方案 → 反造假 / 反训练营审计 → 提交前检查
- **五张避雷雷达**：骗局岗与「黑奴岗」、工商与舆情背调、面试与 Offer 算账、劳动合同红线、兼职与副业割韭菜
- **14 条 JD 潜台词翻译表** + BOSS直聘 真实薪资折算公式
- **BOSS直聘 算法打法**：喂养推荐算法、双休/五险一金/规模/活跃度安全筛选、融资阶段筛选法、开场白话术
- **Ego 浏览器实操 Runbook**：筛选顺序、18 个字段的抽取表、9 条硬性过滤、可复算的 S/A/B/C 打分、批量限速与断点续跑、风控停机条件、工商背调与输出模板
- **可直接复制的 HR 反问话术库**

---

## 安装

### 方式一：克隆后放入 Agent 的 skills 目录（Claude Code 等）

```bash
git clone https://github.com/zhanglove2003/job-hunter-shield.git
mkdir -p ~/.claude/skills
cp -r job-hunter-shield/skills/job-hunter-shield ~/.claude/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/zhanglove2003/job-hunter-shield.git
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\job-hunter-shield\skills\job-hunter-shield "$env:USERPROFILE\.claude\skills\"
```

装好后目录结构应为：

```text
~/.claude/skills/job-hunter-shield/
├── SKILL.md
└── references/
    ├── resume-playbook.md
    ├── boss-and-scam-radar.md
    └── ego-browser-runbook.md
```

### 方式二：其他 Agent / 手动使用

任何能读文件的 Agent 都可以直接用：把 [SKILL.md](skills/job-hunter-shield/SKILL.md) 交给它，并允许它按需读取 `references/` 下的两个参考文件。
`SKILL.md` 的 frontmatter 里写的是 `allowed-tools: google web_browser_agent`（Google AI Studio / Gemini 的写法），换成你所用 Agent 的搜索与浏览器工具名即可，正文逻辑不变。

### 方式三：只想自己看

直接读 [SKILL.md](skills/job-hunter-shield/SKILL.md) 就够了，它本身就是一份完整的方法论。

---

## 怎么触发

装好后直接说人话：

- 「用求职避雷技能帮我改简历」→ 进入模式 ①
- 「帮我翻译这个 JD 潜台词」/「这份合同有问题吗」→ 进入模式 ②
- 「开浏览器帮我筛一下 BOSS直聘 上南京的嵌入式实习」→ 进入模式 ③

没有明确任务时，Skill 会先问你选哪一个模式，而不是瞎猜。

---

## 它不会做什么（重要）

- **不帮你造假**：伪造学历、把二本写成一本、编造不存在的公司实习 —— 会直接拒绝，并给一个诚实的替代方案。
- **不编造黑料**：查不到负面舆情就说查不到，不会替某家公司「编」一条差评。
- **不下法律结论**：合同红线检查是风险筛查，不是法律意见；真正的争议请走 12333 / 劳动监察大队 / 劳动仲裁委。
- **不越界操作**：浏览器模式下只浏览、筛选、读取；除非你明确要求，否则不会替你打招呼或投简历。

---

## 参与贡献：这是这个仓库真正的意义

招聘陷阱之所以能一直得手，是因为每个受害者都是孤例。把经历写下来，它就变成了后来者的护身符。

**任何人都可以提 Issue 补充，不需要会写代码：**

| 你想补充 | 用哪个入口 |
|---|---|
| 踩过的坑、骗子公司、话术原话 | [🚩 补充避雷案例](https://github.com/zhanglove2003/job-hunter-shield/issues/new?template=scam-case.yml) |
| 一条新的 JD 黑话 / 翻译要修正 | [💬 新增或修正潜台词词条](https://github.com/zhanglove2003/job-hunter-shield/issues/new?template=jd-euphemism.yml) |
| 现有规则有误、过时、或者不适用 | [🛠 纠错与规则改进](https://github.com/zhanglove2003/job-hunter-shield/issues/new?template=correction.yml) |
| 新想法、新模式 | [💡 功能建议](https://github.com/zhanglove2003/job-hunter-shield/issues/new?template=feature.yml) |

提交前请读一遍 [CONTRIBUTING.md](CONTRIBUTING.md) —— 只有三条硬要求：**隐去隐私、说清核实程度、别写人身攻击**。

被核实过的案例会进入 [data/community-cases.md](data/community-cases.md)，长期积累。

---

## English

**job-hunter-shield** is an agent skill for job seekers — especially students, fresh graduates, and first-timers — that (1) crafts honest, high-conversion resumes, (2) decodes JD euphemisms and estimates real salary, and (3) audits job postings, offers, and labor contracts against a five-scenario scam radar, with browser automation support for Boss直聘.

Install: copy `skills/job-hunter-shield/` into your agent's skills directory (e.g. `~/.claude/skills/`). Contributions are welcome via Issues — scam cases, new euphemism entries, and corrections — in Chinese or English.

---

## License

[MIT](LICENSE) · 欢迎 fork、改造、翻译，帮到更多人。
