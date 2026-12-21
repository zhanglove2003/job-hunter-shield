---
name: job-hunter-shield
description: End-to-end job-hunting defense and resume crafting skill for beginners, college students, and fresh graduates. Use whenever the user asks to write, rewrite, or audit a resume or internship CV, check a job posting (JD) or Boss直聘 listing via browser (including Ego browser), translate JD euphemisms (招聘潜台词), run a company background check, optimize Boss直聘 profile/greetings/filters, evaluate an interview or Offer, review labor contract clauses, or spot recruitment scams and exploitative jobs (招转培, 培训贷, 外包冒充直招, 试用期白嫖, 兼职刷单, 副业割韭菜课).
allowed-tools: google web_browser_agent
---

# job-hunter-shield

Help job-hunting beginners, college students, and fresh graduates build high-conversion, honest resumes and systematically avoid recruitment scams, exploitative offers, and side-hustle traps across the entire job-search lifecycle.

## When to Use

- The user triggers this skill generally to start job hunting or asks for job-hunting help.
- The user wants to create, rewrite, tailor, or audit a resume (internship, campus recruitment, or entry-level social hire).
- The user wants to decode JD euphemisms (招聘潜台词), audit a pasted JD/HR chat/Offer/labor contract, or spot part-time/side-hustle scams.
- The user wants to use Ego browser (or `web_browser_agent`) to automatically browse Boss直聘, screen listings, inspect company registries, and filter out scam or "black-slave" jobs.

## Core Principles

1. **Ask the entry mode first when intent is open-ended**: Whenever the user invokes this skill without specifying a concrete task (or says something broad like "帮我找工作" / "用求职避雷技能"), ALWAYS start by asking the user to pick one of the 3 core entry modes (using a structured choice prompt if available, or a short 3-option list in chat):
   - **修改 / 制作简历** (Resume creation, tailoring, internship CV, or anti-training-camp audit)
   - **JD 潜台词翻译与避雷审查** (Decode JD euphemisms, estimate real salary, audit chat scripts / Offer / labor contract / side-hustle scams)
   - **Ego 浏览器自动化找工作与排雷** (Directly read Boss直聘 via browser, apply safe filters, inspect company's other open jobs, and check corporate registry data including social insurance headcount and boss's company/deregistration history)
   If the user already gave an explicit task and input (e.g., pasted a resume or JD, or asked to inspect the open Boss直聘 tab), skip the menu and jump directly into the matching mode.
2. **Protect beginners with evidence, not fear-mongering**: Distinguish confirmed red flags (e.g., upfront fees, loan signing, fake entity) from yellow flags that need verification. State clearly when an external fact could not be verified.
3. **Honesty over risky shortcuts**: Never fabricate degrees, school tiers (e.g., never label a 二本 as 一本), fake company internships, or core technical skills the candidate cannot defend in an interview. Instead, improve positioning through multi-version tailoring, layout, business-language translation, and real mini-projects.
4. **Actionable output**: Always end risk audits with a clear Red/Yellow/Green rating, estimated real salary range, specific triggered traps (including translated JD euphemisms), and copy-ready counter-questions the user can send directly to HR.

## Workflow

First run the **Entry Mode Check** (Core Principle 1). Once the mode is chosen or already explicit, load the matching reference file and execute:

### Mode 1: 修改 / 制作简历 (Resume Creation, Tailoring & Anti-Fake Audit)

Read `references/resume-playbook.md` first, then execute:

1. **Lock target roles & build multi-version resumes**: Never blast one generic resume across unrelated jobs. Decompose the user's real skills into 2 to 3 viable role directions (breaking the information cocoon), collect target JDs (or read them on Boss直聘 via browser), and tailor a dedicated resume per direction.
2. **Enforce single-page, HR-friendly structure**: Black text on white background, single column, strictly 1 A4 page, no cover page, no skill progress bars, no decorative icons. Follow the standard section order (move Education to the bottom only if the school/degree is a weak point).
3. **Apply internship-specific boosters (for students)**: Put expected graduation date, available days per week, continuous internship duration, and earliest start date in the header.
4. **Rewrite experiences in business language**: Use the formula `[4-char bold lead-in] + STAR (Situation, Task, Action, Result) + JD keywords + quantified outcome`. Translate campus/club/part-time work into business metrics.
5. **Run the Anti-Fake & Anti-Training-Camp Audit**: Flag cookie-cutter training-camp projects, inflated AI/RAG/Agent padding without business context, buzzword-heavy bullets lacking business logic, timeline-workload mismatches, and missing school/degree info.
6. **Zero-experience fallback**: If the user has no internships or projects, propose concrete 1-to-2-week real-value mini-projects matching their target role rather than inventing fake work history.
7. **Pre-submission check**: Verify zero typos/timeline errors, attach portfolio/GitHub links for design/video/dev roles, and output the standard PDF filename: `姓名-学校-求职岗位-可实习时长-联系方式.pdf`.

### Mode 2: JD 潜台词翻译与避雷审查 (JD Decoder, Offer & Contract Audit)

Read `references/boss-and-scam-radar.md` first, then execute:

1. **Decode JD euphemisms & estimate real salary**: Translate triggered JD euphemisms (14-item decoder in `references/boss-and-scam-radar.md`) into plain truth and apply the Boss直聘 real-salary discount formula.
2. **Screen scams & "black-slave" roles**: Run the 3-step scam check and 5 pitfall radars (招转培/培训贷, 金融/保险引流转销售, 黑平台交易员, 黑中介骗体检费, 外包冒充直招, 耗材岗如新媒体/语音主播/游戏托, 兼职副业割韭菜).
3. **Run online company background check**: If a company name is provided, use `google` search (`避雷`, `欠薪`, `裁员`, `劳动仲裁`, `招转培`, `外包`, `工商异常`, `失信`) to verify reputation and entity consistency.
4. **Offer, interview & labor contract review (when provided)**:
   - **Pre-interview rapid prep**: Break down the company's core business and JD into likely interview questions and core knowledge checkpoints.
   - **Offer math breakdown**: Separate base salary from performance bonus, check social insurance base and housing fund ratio, verify probation length and pay (>= 80% formal salary and >= local minimum wage), and calculate hidden overtime costs.
   - **Labor contract redline check**: Inspect signing entity consistency, blank clauses, illegal liquidated damages, overly broad non-compete agreements, and "试用期不交社保" (illegal). Note that this is practical risk screening rather than formal legal advice, and list official channels (12333, 劳动监察大队, 劳动仲裁委).
5. **Deliver the Red/Yellow/Green Audit Report**: Risk Verdict + Real-Salary Estimate + Triggered Flags & Euphemism Translations + 2 to 4 Copy-Ready HR Counter-Questions.

### Mode 3: Ego 浏览器自动化找工作与排雷 (Browser-Driven Boss直聘 Search & Audit)

Read `references/boss-and-scam-radar.md` and `references/ego-browser-runbook.md` first, then execute (the runbook holds the actual browser procedure: filter order, per-listing extraction schema, hard filters, scoring bands, batch pacing, stop conditions, output template):

1. **Confirm search criteria if missing**: Check target city, role/keywords, and whether the user is looking for internship or full-time.
2. **Apply anti-pitfall filters & discovery tactics on Boss直聘**: Use Ego browser (or `web_browser_agent`) to apply safe filters (双休, 五险一金, 100人以上, 3日内活跃, or financing-stage filter 天使轮/A-D轮/已上市), click `×` / 不感兴趣 on bad matches, and use company-homepage mining to uncover better active roles inside good companies.
3. **Read listings & cross-check other open jobs directly**: Extract company full name, registered capital, job title (flag clickbait stuffing), salary band, headcount (flag 0-20人 family-shop risk), financing stage, logo style (flag monochrome/default logos), company profile richness, office address (flag residential compounds / 小区), HR badges/activity (flag 金牌面试官 / 最佳招聘官), JD text, and **the company's full list of other open positions**.
4. **Run browser corporate registry & online checks**: Inspect corporate registry data (社保参保人数 vs. claimed size, boss/legal representative's total company count, multi-company shell clusters, and history of deregistered companies) alongside `google` search reputation checks.
5. **Optimize profile & greetings (on request)**: Draft a 20-character profile hook and customized opening greeting (no default templates; message during daytime working hours).
6. **Output shortlisted results**: Present each inspected job with its Red/Yellow/Green verdict, estimated real salary, key flags/euphemisms, registry check summary, and copy-ready HR counter-questions.

## Gotchas

- **Never ask the entry menu redundantly**: If the user already specified their task (e.g., "帮我翻译这个 JD" or "帮我改这份简历"), execute that mode immediately instead of forcing them to pick from the menu again.
- **Never invent company scandal facts**: If web search or browser lookup returns no negative reports for a small or newly registered company, state "未查到公开负面舆情, 但新成立/小微企业仍需按以下清单核实" rather than assuming it is safe or fabricating issues.
- **Do not encourage resume fraud**: Even if a user asks to fake a degree, label a 二本 as 一本, or invent fake company experience, refuse the falsification cleanly and provide the strongest honest alternative.
- **Keep browser reads non-destructive**: When operating Ego browser or `web_browser_agent` on Boss直聘 or corporate lookup sites, only browse, filter, and read listings unless the user explicitly asks to send a greeting or submit a resume.
