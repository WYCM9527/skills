# model-team

Cursor 按需触发的多模型协作工作流。平时默认不介入，只在输入 `/model-team` 或明确说出「开启多模型协作」「用多模型协作来做」时启用，配合 Plan 模式按「规划 → 拍板 → 执行」跑完大任务。

## 角色分工与阶段模型

| 角色 | 位置 | 适用阶段 | 默认模型 | 职责 |
| --- | --- | --- | --- | --- |
| 主代理 | 当前对话 | 规划阶段 / 执行阶段 | 规划选 `Fable 5.2 max`；执行设 `Opus 5.5` | 听懂需求、拆解任务、出计划、前端与视觉实现、验收子代理产物、向用户汇报 |
| `advisor` | 子代理（只读） | 规划阶段 + 执行补审 | `gemini-4-carbon-high` | 大方案独立给第二份方案；拍板前审流程与文案草稿、实现后按需补审新增部分（不评视觉） |
| `research-worker` | 子代理（固定只看不改） | 规划阶段 + 执行阶段 | `claude-opus-5-5-high` | 多来源大型联网调研、进已登录的后台只看现状（保留浏览器 MCP，始终只看不改） |
| `backend-worker` | 子代理 | 仅执行阶段 | `claude-opus-5-5-max` | 接口已定死、与页面无关的成块后端、算法、数据处理与性能优化 |
| `browser-worker` | 子代理 | 仅执行阶段 | `claude-opus-5-5-max` | 要登录后台的网页操作、多步或跨网站的流程、需反复尝试的网页交互 |

配套的四个子代理定义在 `assets/agents/` 下，需要一并放入 Cursor 的 `agents/` 目录。

## 安装

### 方式一：克隆仓库一键安装（本机或 Remote-SSH 服务器）

在运行 Agent 的那台机器上执行（Remote-SSH 开发时需在服务器终端执行）：

```bash
git clone https://github.com/WYCM9527/skills.git /tmp/wycm9527-skills
bash /tmp/wycm9527-skills/model-team/scripts/install.sh
```

默认写入 `~/.cursor/skills/model-team/` 和 `~/.cursor/agents/{advisor,research-worker,backend-worker,browser-worker}.md`。

若使用 Cursor CLI（CLI 不读取 `~/.cursor/agents/`）或只想对单个项目启用，改用 `--project` 写入项目目录：

```bash
bash /tmp/wycm9527-skills/model-team/scripts/install.sh --project /absolute/path/to/repo
```

### 方式二：通过 `npx skills` 安装技能后再补装子代理

```bash
npx skills add WYCM9527/skills --skill model-team
bash ~/.cursor/skills/model-team/scripts/install.sh --agents-only
```

若 `npx skills` 将技能装到了 `~/.agents/skills/model-team/`，把第二行路径改成对应目录即可。

安装完成后，在已打开的远程窗口里执行一次 `Reload Window`，并新开一个对话使新子代理生效。

## 使用

1. **一次性设置 Build 执行模型**：在计划卡片 `Build` 按钮旁的下拉菜单中，把执行计划使用的模型从默认的跟随聊天模型改为 `Opus 5.5`（Cursor 会保存在 `plan-execution` 配置槽位，之后每次点 `Build` 自动切换；若你当前界面布局里 `Build` 按钮旁没有该菜单，则在点 `Build` 前手动把聊天模型切回 `Opus 5.5`）。
2. **切到 Plan 模式并发起需求**：按 `Shift+Tab` 切到 Plan 模式，在模型选择器中选 `Fable 5.2 max`，输入 `/model-team` 加你的需求（或在消息里写「用多模型协作来做」）。若忘了切模型，主代理会提醒一次并继续往下做。
3. **规划阶段双轨、预审与自包含计划**：主代理按需调用 `research-worker`（固定只看不改）查资料或看已登录后台现状，并调用 `advisor`（独立方案 + 审流程与文案草稿）；生成的 `.plan.md` 会同时写明子代理待办分工与「执行协作约束」（不传 `model` 参数、后台并行与 `resume` 验收、前端做完另起 `advisor` 增量补审等），确保后续换模型、上下文压缩或在新标签页执行都不跑偏。规划途中可以随时发消息补充，正在跑的子代理会转到后台继续；子代理卡片显示 `Finished` 后主代理会自动接手，先说一句再核实意见、说明采纳情况并出计划，这段可能要几分钟，不用再发消息。
4. **对着计划拍板**：确认计划后在本机点击 `Build`（不要选 `Build in Cloud`，云端 VM 读不到用户目录里的子代理），主代理自动（或手动）切到 `Opus 5.5` 进入执行阶段。
5. **并行实现、补审与验收**：主代理后台派发 `backend-worker` / `browser-worker`（遇到新调研仍派 `research-worker`），自己完成前端，对计划外新增的文案与交互做一次 `advisor` 补审后验收汇报。

## 目录结构

```text
model-team/
├── SKILL.md                       # 协作分工与规划/拍板/执行节奏
├── README.md                      # 安装与使用说明
├── scripts/
│   └── install.sh                 # 安装技能与四个配套子代理
└── assets/
    └── agents/
        ├── advisor.md
        ├── research-worker.md
        ├── backend-worker.md
        └── browser-worker.md
```
