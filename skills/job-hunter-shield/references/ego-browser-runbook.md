# Ego Browser Runbook: Batch JD Reading, Filtering & Audit

Operational companion to `boss-and-scam-radar.md`. The radar file says **what** to judge; this file says **how to actually run it** in a browser session without missing fields, hammering the site, or getting the account flagged.

## 0. Before Anything

1. **Read the browser manual first.** Run `ego-browser skill` in a shell and read the whole guide up to `[ego-browser:skill] end of guide`. If the output is truncated, write it to a temp file and read it fully. Re-read after context compaction or a tool upgrade. Never improvise browser commands from memory. If `ego-browser` is missing, install ego lite from https://lite.ego.app/ (official skill: https://github.com/citrolabs/ego-lite); if the command exists but `skill` is unknown, run `ego-browser upgrade` first.
2. **Reuse the user's own logged-in session.** Do not ask for a password, do not export cookies, do not open a second account or an incognito parallel session.
3. **Read-only boundary.** Browse, filter, and read. Do **not** click 打招呼 / 立即沟通 / 投递简历 / 收藏 unless the user explicitly asks for that in this turn. Greeting text may be drafted for the user to send, never auto-sent.
4. **Lock the scope before searching** (ask only for what is missing): city, keywords, internship vs full-time, graduation year, degree, acceptable company size, blacklist keywords, and how many listings to inspect this run.
5. **Write down the filter set you applied.** It goes into the report header so the run is reproducible.

## 1. Search & Filter Operation

Drive the site the way a human does — type in the search box and click the visible filter controls. Do **not** hand-craft or guess query-string parameters; they change and are not stable.

1. Open the search page for the primary keyword, then apply filters in this order (each click narrows the next list):
   - 求职类型 (实习 / 校招 / 社招)
   - 城市 and 区
   - 经验 (在校/应届 + 经验不限)
   - 学历 (本科 / 大专 / 学历不限)
   - 公司规模 (按用户口径，例如只要 20-99人 / 100-499人)
   - 融资阶段 (天使轮 / A轮 / B轮 / C轮 / D轮及以上 / 已上市) — see §1.2 of the radar file
   - 活跃度 (3日内活跃)
2. Run the same keyword set for each adjacent keyword (嵌入式软件 / 嵌入式 / 单片机 / 固件 / 嵌入式实习). Different keywords surface different companies.
3. **Feed the algorithm while you browse**: click `×` / 不感兴趣 on mismatched or low-quality cards instead of ignoring them.
4. **Collect links before opening them.** Read the result list, capture every `job_detail/<id>` link plus its card title, then dedupe by id. The list card is only a pointer — salary band, address, headcount and closing date on the card are not reliable.
5. **Open detail pages one at a time** (see §5 for pacing). The detail page is the single source of truth for every field in §2.
6. **Company-homepage mining**: when a company looks good but the current posting is unsuitable or stale, open the company homepage, filter by city, and read its other open positions.

## 2. Per-Listing Extraction Schema

Extract every row below for every job. If a field is not shown on the page, write `未标注` and mark it 待核实 — never infer or fill it in from prior knowledge.

| # | Field | Where it comes from | Why it matters |
|---|---|---|---|
| 1 | 岗位链接 + job id | list page | dedupe key, evidence |
| 2 | 岗位名（原样） | detail page | flag 标题堆砌 (无压力/不加班/包吃住/急招) |
| 3 | 薪资带（原文） | detail page | then run the real-salary discount formula |
| 4 | 城市 / 区 | detail page | commute reality check |
| 5 | 工作地址（完整） | **detail page only** | 居民楼/公寓/小区 → drop |
| 6 | 公司全称（工商全称） | company page | needed for registry + reputation check |
| 7 | 公司规模 | detail page | apply the user's size 口径 |
| 8 | 融资阶段 | company page | quality filter |
| 9 | 行业 | company page | direction overlap |
| 10 | 公司简介丰富度 | company page | sparse profile = yellow flag |
| 11 | Logo 风格 | list/company page | 黑白/默认占位 → yellow flag |
| 12 | HR 活跃度 + 徽章 | detail page | 3日内活跃; 金牌面试官 → high-turnover warning |
| 13 | 学历 / 经验 / 届别要求 | detail page | hard filter |
| 14 | 招聘截止日 | detail page | expired-listing filter |
| 15 | JD 原文 | detail page | euphemism decoder + keyword matching |
| 16 | 公司其他在招岗位 | company page | shell-company and 招转培 signals |
| 17 | 硬性门槛 | JD text | 统招 / 绩点 / CET-4 / 硕士 / 挂科 |
| 18 | 技能关键词命中 | JD text vs resume profile | scoring input |

**Address is mandatory from the detail page.** The list card shows a district at best; a 居民楼 address is only visible after opening the job.

## 3. Hard Filters (run before scoring; any hit = drop)

Apply in this order and record the reason for every drop:

1. **过期 (expired)** — 截止日 earlier than today, or the page shows 已下线 / 停止招聘. *Seen in practice: a listing still being recommended while its 截止日 read 2022.11.30.* Always read 截止日 even when the card looks active.
2. **届别不符** — graduation year outside the user's target (e.g. 2027届). Treat `毕业时间不限` as a pass, but re-check the JD body: a `毕业时间不限` header with a 2026届 requirement in the text is a real case.
3. **学历硬卡** — 硕士 / 博士 required → drop unless the user has it.
4. **经验硬卡** — 3-5年 / 5年以上 → drop for 在校 / 应届 candidates.
5. **规模口径** — drop 0-20人 unless the user opts in; keep the sizes the user asked for.
6. **地址红线** — 居民楼 / 公寓 / 小区 / 住宅 / 无门牌 → drop.
7. **话术红线** — 管培生 / 合伙人 / 学徒 / 小白 / 培训生 / 包就业 / 先培训后付费 → drop or 高危.
8. **实体存疑** — no 工商全称, 代招, 财税/人力公司代发 → flag, do not silently drop.
9. **薪资异常** — 面议, or a band far off the city/role median → flag (not drop).

## 4. Scoring (reproducible, not vibes)

Never output a bare ★★★. Output a number plus the reason it got that number, so the same JD scored twice gives the same answer.

- **Skill match** — count JD requirement keywords hit against the resume profile:
  - 核心技能 (STM32 / FreeRTOS / 裸机 / C / C++ / Linux 驱动 / ROS 2 / Rust …) weight **3**
  - 工具链与接口 (I2C / SPI / UART / ADC / PWM / CAN / IWDG / Keil / CMake …) weight **2**
  - 加分项 (MQTT / LoRa / BLE / OTA / 上位机 / 英文 datasheet …) weight **1**
  - Normalize by the number of core requirements the JD lists → 0-100.
- **Direction overlap** — 岗位方向 vs 简历方向 (same / adjacent / unrelated).
- **Positive gates** — 明确 2027届, 明确接受实习, 薪资高于期望, 地点在目标城市.
- **Negative gates** — any 高危 flag from §3 or the radar file caps the score.
- **Bands** — S ≥ 80 · A 65-79 · B 50-64 · C < 50. A hard-filter hit is not a C, it is a drop (`×`).

## 5. Batch Loop Discipline

- **Batch size** — 10-20 detail pages per pass, then stop, write the results, and report progress before continuing.
- **Pacing** — 3-8 s randomized wait between page loads; one tab, one page at a time; take a longer pause every ~20 pages. No parallel tabs on the same site.
- **Dedupe** — keyed by job id; keep a `seen` set so a re-run only opens new ids.
- **Resume from a crash** — append one record per line (JSONL) or one table row as you go, so an interrupted run never loses work; re-running skips seen ids.
- **Failure** — a detail page that fails twice → mark `读取失败`, keep the URL and reason, move on. Never retry in a loop.
- **Output** — `jobs-YYYYMMDD-<city>.md` (markdown table) plus an optional `.jsonl` beside it. On re-runs add a 变更区: 本次新增 / 已失效 / 条件变化.

## 6. Stop Conditions (风控 — stop and tell the user)

Stop immediately, report what happened, and do not attempt to work around any of these:

- 验证码 / 滑块 / 人机校验
- 「账号异常」/「操作过于频繁」/ 强制重新登录
- A page asking for payment, 实名认证, bank card, or ID upload
- Any rate-limit banner, or the list stops refreshing normally

Hard boundaries: never automate greeting / messaging / 投递; never open a second session; never use another account. On a fresh or risk-flagged account, cut the volume in half and slow the pacing.

## 7. Registry & Reputation Pass (shortlisted companies only)

1. In the same browser session, open the corporate registry (国家企业信用信息公示系统 / 爱企查 / 天眼查 / 企查查) and read: 社保参保人数 (latest annual report), 法定代表人名下公司数, 注销/吊销历史, 成立日期, 注册资本, 经营异常, 失信被执行人.
2. Then search the exact registered name: `<公司全称> 避雷 OR 坑`, `<公司全称> 欠薪 OR 裁员 OR 劳动仲裁`, `<公司全称> 招转培 OR 培训贷 OR 外包`.
3. Cross-check: claimed headcount vs 参保人数 (100-499人 claimed with 0-3 insured = 高危), 工商全称 vs the entity on the interview invite or contract, 在招岗位数 vs company size.
4. If nothing negative turns up, write `未查到公开负面舆情，但新成立/小微企业仍需按清单核实` — never invent a scandal and never call it safe.

## 8. Output Template

One table per city, matching the report format already in use:

```markdown
| 公司 | 岗位 | 薪资（原文 → 折算） | 规模/状态 | 地址 | 打分 | 评级 | 命中/缺失技能 | 红旗 | 链接 |
|---|---|---|---|---|---|---|---|---|---|
```

Then, below the tables:

- **本次新增 / 已失效** — diff against the previous run
- **淘汰原因统计** — how many were dropped by each hard filter (shows whether the filter set is too tight)
- **待核实** — fields that were `未标注`, plus registry mismatches
- **可复制的反问话术** — 2-4 per shortlisted job, from §7 of the radar file

## 9. Failure Modes Seen in Practice

- Listing still recommended while its 截止日 is years past → always read 截止日.
- `毕业时间不限` in the header, 2026届 hard requirement in the JD body → read the body.
- Address only visible on the detail page → never judge address from the list card.
- BOSS 标注的公司规模 vs 工商参保人数 mismatch → both numbers go in the report.
- 面议 / 待核实 salaries → keep the raw text, mark the estimate as an estimate.
- Title stuffed with 无压力/不加班/包吃住 → treat as a negative signal, not a benefit.
- HR 金牌面试官 badge on a 0-20人 company → 高危.
