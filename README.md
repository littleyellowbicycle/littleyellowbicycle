### 我在用 agent 干"能验收"的活

不是让 AI 写 demo，是让 AI 写**能被检查的东西**：几何能反算回公式、看板能读到真实会话、皮肤能被输入法解析。
判断对错的方式只有一个——自己看图、数像素、量尺寸。

---

**🔧 参数化两级齿轮减速器** — [vibe-cad-gearbox](https://github.com/littleyellowbicycle/vibe-cad-gearbox)
不画一张草图，用自然语言指挥 AI 写 CadQuery：渐开线 / 变位 / 根切 / 重合度 / 啮合干涉全由脚本判定，
产出 STEP 实体 + DXF 图纸 + 6 张渲染图。约 1500 行，3 套方案，7 条数学单测，
CI 每次 push 在干净 Windows 机器上重装内核重出全部几何。
→ [8 页作品集 PDF](https://github.com/littleyellowbicycle/vibe-cad-gearbox/blob/main/portfolio/portfolio.pdf) ·
[人机协作记录](https://github.com/littleyellowbicycle/vibe-cad-gearbox/blob/main/docs/vibe-coding-log.md)（含 AI 犯的错和我的原话）

**🛫 Agent 空管中心** — [dsh-atc](https://github.com/littleyellowbicycle/dsh-atc)
DSH 左侧栏一块面板，一屏看完本机所有 agent 在干什么。7 种异构会话存储统一读，纯本地推断、**零 token**；
路由过宿主准入检查挡 DNS rebinding。`dsh plugin add dsh-atc` · npm v0.23.1 · 已被 awesome-dsh-plugin 收录。

**🐋 鲸鱼娘输入法皮肤** — [sogou-skin-whale-girl](https://github.com/littleyellowbicycle/sogou-skin-whale-girl)
五套配色成品 + 33 个生成脚本 + 14KB 踩坑记录。单一配置源 → HTML+Edge 无头逐帧渲染 → APNG → 打包校验。
非商业二创（CC BY-NC-SA 4.0）。

---

**开源贡献**：13 个 PR 被合入 — SGLang（NPU 路径 bugfix、远程权重加载适配）、Ascend-SGLang（量化配置修复、主线同步）、
social-auto-upload、awesome-dsh-plugin。

**在用的东西**：Python / CadQuery·OCP / numpy / FastAPI / Vue / Node·TypeScript / vLLM-Ascend·MindIE·SGLang /
DSH 插件与 skill / Claude·DSH·codex·opencode
