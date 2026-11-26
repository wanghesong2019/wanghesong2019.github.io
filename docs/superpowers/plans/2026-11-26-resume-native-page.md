# 简历页原生化改造 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 把 `/resume` 从 iframe 嵌 PDF 改为原生 Astro 页面，用站点「工程日志 / 手稿纸」视觉重排简历，并删除 PDF 下载通道。

**Architecture:** 简历内容（姓名/意向/联系方式/教育/技能/工作/项目/论文专利）从 `career-ops/output/cv-wanghesong-master.html` 逐字搬入 `src/pages/resume.astro` 的 `.cv` 容器，丢弃其自带白底蓝字 CSS；在 `global.css` 新增一段 `.cv-*` 样式，全部复用站点设计 tokens。删除 `public/resume.pdf`。

**Tech Stack:** Astro 5（静态站点，无测试框架，验证靠 `npm run build` + 人工查看）。

**Spec:** `docs/superpowers/specs/2026-11-26-resume-native-page-design.md`

## Global Constraints

- 站点设计 tokens（`src/styles/global.css`）：纸底 `--paper: #F5EFE1`、墨色 `--ink: #24211A`、淡墨 `--muted`、更淡 `--faint`、铜绿强调 `--accent: #2F6E5E`、`--accent-deep`、细线 `--rule`、衬线 `--serif`（Georgia/Songti）、等宽 `--mono`、机器纸带 `--machine-bg`/`--machine-border`。所有新样式必须复用这些变量，不硬编码颜色。
- 简历内容源：`D:\work\jobfinding\career-ops\output\cv-wanghesong-master.html`，正文为 93–246 行（`<div class="page">` 内）。文字**逐字照搬、不得增删改**。
- 删除 `public/resume.pdf`，最终 `https://wanghesong2019.github.io/resume.pdf` 返回 404。
- 不做打印优化（不写 `@media print`、不加打印样式）、不加任何下载/导出入口。

## Review Focus

| # | 输入 / 失败模式 | 期望行为 | 由谁钉住 |
|---|---|---|---|
| 1 | 长项目/难点/成果行、`<span class="metric">`、`<code>` 在搬运时丢字/改字 | 逐字一致 | Task 1 Step 4 |
| 2 | 联系方式行 4 个 `nowrap` 片段在窄屏（<560px）溢出 | 可换行、不横向溢出 | Task 1 Step 5 |
| 3 | `.cv` 内裸 `<code>`/`.metric` 无样式，退回纯文本 | 有站点「机器纸带」/铜绿强调样式 | Task 1 Step 4 |
| 4 | 残留 `resume.pdf` 引用、`@media print`、下载按钮 | 全部清除，`/resume.pdf` 404 | Task 2 Step 2/3 |
| 5 | 正文里的 `&lt;think&gt;`、`\xNN`、`≤`、中文标点使 Astro JSX 编译失败 | `npm run build` 通过 | Task 1 Step 3 |

---

### Task 1: 原生简历页（内容 + 样式）

**Files:**
- Modify: `src/pages/resume.astro`（整体重写）
- Modify: `src/styles/global.css`（在「项目 / 关于 / 简历」分区后追加「—— 简历 ——」段）

**Interfaces:**
- Consumes: `Base` 布局（`import Base from '../layouts/Base.astro'`，props `title`）。
- Produces: `.cv` 容器及其子类 `.cv-head/.cv-name/.cv-target/.cv-contact/.cv-section/.cv-section-title/.cv-edu/.cv-skill/.cv-job/.cv-job-head/.cv-job-company/.cv-job-meta/.cv-proj/.cv-proj-head/.cv-proj-name/.cv-proj-meta/.cv-proj-desc/.cv-metric/.cv-paper/.cv-patent`，供 global.css 中同名选择器命中。

- [ ] **Step 1: 在 `global.css` 追加 `.cv-*` 简历样式段**

在文件末尾（或「项目 / 关于 / 简历」分区之后）加 `/* —— 简历 —— */` 段。排版映射要求：
- `.cv`：作为文档容器，不设新背景（沿用纸底）；段落正文用 `var(--sans)` 墨色。
- `.cv-name`：`var(--serif)`、700、大字号（约 2rem）、`var(--ink)`。
- `.cv-target`：`var(--mono)`、小字号、`var(--accent)`（意向高亮）。
- `.cv-contact`：`var(--mono)`、小字号、`var(--faint)`，片段间用 `|` 分隔，允许 `flex-wrap: wrap`。
- `.cv-section-title`：`var(--serif)`、700、约 1.15rem、`var(--ink)`，底边 `1px solid var(--rule)`；内嵌 `.en` 用 `var(--mono)`、`var(--faint)`、小一号。
- `.cv-job-head` / `.cv-proj-head`：`display:flex; justify-content:space-between; align-items:baseline`，左侧标题 `var(--ink)` 加粗（`--serif` 或加粗 `--sans`），右侧时间 `var(--mono)`、`var(--faint)`、`nowrap`。
- 正文 `b/strong` 用 `var(--ink)`；`.cv-metric` 用 `var(--accent)`、600（对应源里的 `<span class="metric">`）；列表用 `var(--muted)`。
- `.cv code`：复用机器纸带样式（`var(--mono)`、`var(--machine-bg)` 底、`1px solid var(--machine-border)`、无圆角、`.86em`）。

- [ ] **Step 2: 重写 `src/pages/resume.astro`**

保持 `Base title="简历"` 包裹；页面顶部保留 `<h1>简历</h1>` 与一句话副标题「AI Agent / 大模型应用开发方向。」。删除 iframe 与「下载 PDF」按钮。

将源文件 93–246 行内容逐字搬入 `<div class="cv">`，结构骨架：

```
<div class="cv">
  <header class="cv-head">
    <div class="cv-name">王贺松</div>
    <div class="cv-target">求职意向：AI全栈开发</div>
    <div class="cv-contact">…（4 个联系片段）…</div>
  </header>
  <section class="cv-section"><h2 class="cv-section-title">教育经历<span class="en">Education</span></h2>…</section>
  <section class="cv-section"><h2 class="cv-section-title">个人技能<span class="en">Skills</span></h2>…</section>
  <section class="cv-section"><h2 class="cv-section-title">工作经历<span class="en">Work Experience</span></h2>…</section>
  <section class="cv-section"><h2 class="cv-section-title">项目经历<span class="en">Projects</span></h2>…</section>
  <section class="cv-section"><h2 class="cv-section-title">论文专利<span class="en">Publications &amp; Patents</span></h2>…</section>
</div>
```

映射规则（保证逐字）：源 `div.name/target/contact/rule` → `cv-name/cv-target/cv-contact`；`div.section-title` → `h2.cv-section-title`（内嵌 `span.en` 保留）；`edu-item` → `cv-edu`；`skill-item` → `cv-skill`；`job` → `cv-job`（`job-head`→`cv-job-head`，`job-company`→`cv-job-company`，`role` 保留，`job-meta`→`cv-job-meta`，`ul/li` 保留）；`proj` → `cv-proj`（`proj-name/meta/desc` 对应 `cv-proj-name/meta/desc`，`desc` 里的 `span.metric` → `span.cv-metric`）；`paper-item/patent-list/patent-item` → `cv-paper/cv-patent`；链接保留 `<a href>`。

源里的 `&lt;think&gt;`、`&amp;`、`\xNN`、`≤` 等字符**原样保留**，不额外转义。

- [ ] **Step 3: 构建验证**

Run: `npm run build`
Expected: 构建成功，无 Astro 编译错误；`dist/resume/index.html` 生成。

- [ ] **Step 4: 内容与样式落地校验**

Run: `grep -o "2 的 -128 次方" dist/resume/index.html` 与 `grep -o "搜档率从 0.5% 提升至 5%" dist/resume/index.html` 与 `grep -o "ISSAC 2020" dist/resume/index.html`
Expected: 三处均命中（证明项目/工作/论文内容已逐字落地）。再 `grep -o 'class="cv-metric"' dist/resume/index.html`，Expected: 命中（证明强调样式类已替换）。人工 `npm run dev` 打开 `/resume`，确认纸底、铜绿强调、衬线章节标题、`<code>` 机器纸带样式均已生效。

- [ ] **Step 5: 窄屏检查**

`npm run dev` 打开 `/resume`，浏览器宽度缩到 <560px。
Expected: 联系方式行与各 `.cv-job-head/.cv-proj-head` 不横向溢出，时间标签能换行。

- [ ] **Step 6: Commit**

```bash
git add src/pages/resume.astro src/styles/global.css
git commit -m "feat: 简历页改为原生页面（融入站点视觉）"
```

---

### Task 2: 删除 PDF 并清理引用

**Files:**
- Delete: `public/resume.pdf`

**Interfaces:**
- Consumes: Task 1 已移除 iframe 与下载按钮。
- Produces: 站点内不再存在 `/resume.pdf` 任何引用。

- [ ] **Step 1: 删除文件**

Run: `git rm public/resume.pdf`

- [ ] **Step 2: 引用清零**

Run: `grep -rn "resume.pdf" src public astro.config.mjs 2>/dev/null; grep -rn "@media print" src/styles/global.css src/pages/resume.astro 2>/dev/null`
Expected: 均无输出（无残留 pdf 引用、无打印样式）。

- [ ] **Step 3: 构建 + sitemap 校验**

Run: `npm run build`
Expected: 构建成功。`grep -c "resume.pdf" dist/sitemap-0.xml` 输出 `0`（sitemap 不收录 pdf）。确认 `dist/resume.pdf` 不存在。

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "chore: 删除 resume.pdf（简历不再提供下载）"
```
