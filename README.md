# AI 三层协作项目（规划层 · 监工层 · 干活层）

> 目标：强模型管两头（规划 + 终审），免费/低价模型干中间，人只做决策。

## 目录结构

```
AI项目/
├── README.md                  ← 本文件
├── codex-workspace/
│   └── AGENTS.md              ← Codex 的角色指令（规划层）
├── workbuddy-workspace/
│   └── AGENTS.md              ← WorkBuddy 的角色指令（干活层）
├── muse-监工指令.md            ← Muse 的角色指令（监工层）
└── shared/                    ← 三层共享任务总线
    ├── PLAN.md                ← Codex 写：任务规划（模板已就绪）
    ├── TASK-1.md              ← Muse 写：给 WorkBuddy 单个窗口的指令
    ├── REVIEW.md              ← Muse / Codex 写：审查记录
    └── out/                   ← WorkBuddy 写：产出文件（每个窗口一个子目录）
```

## 三层分工

| 层 | 工具 | 角色 | 读什么 | 写什么 |
|---|---|---|---|---|
| 规划层 | Codex | 项目经理 | 你的想法 | `shared/PLAN.md`、`shared/REVIEW.md`（终审） |
| 监工层 | Muse | 董秘 / 监工 | `PLAN.md`、`out/` | `TASK-N.md`、`REVIEW.md`（初审） |
| 干活层 | WorkBuddy（5~6 窗口） | 员工 | `TASK-N.md` | `out/N/`、`out/N/RESULT.md` |

## 一轮任务怎么跑

1. 你对 Codex 说：`我想做 XX，帮我规划任务大纲：WorkBuddy 怎么干、开几个窗口、每窗目标、Muse 怎么监管、完成标准，写进 shared/PLAN.md`
2. Codex 产出 `PLAN.md`（含窗口分配 + 验收清单）。
3. 你对 Muse 说：`读 shared/PLAN.md，按 muse-监工指令.md 开始监工`。
4. Muse 拆出 `TASK-1.md … TASK-N.md`，每个 WorkBuddy 窗口领一张卡干活，产出写 `out/N/`。
5. Muse 每 10 分钟检查进度，完成后做第一次对抗式审查，写 `REVIEW.md`：
   - 不合格 → 打回对应窗口重做（不惊动 Codex）。
   - 合格 → 通知你，把 `REVIEW.md` 交 Codex 终审。
6. Codex 做第二次对抗式审查，在 `REVIEW.md` 追加终审结论：通过 / 打回 + 逐条理由。
7. 你决定是否部署 / 发布。

## 一次性准备

1. 三个工具打开同一个父目录：`D:\Workbuddy\2026-12-28-13-37-34\AI项目`（或你之后挪到 `D:\AI项目`）。
   - Codex 工作区选 `codex-workspace`，WorkBuddy 工作区选 `workbuddy-workspace`。
   - Muse 开启文件访问权限，范围指向本目录。
2. 三个工具登录同一个 GitHub 账号。若要云同步，在 `AI项目` 根目录 `git init` 后推到私有仓库；不联网也能用（纯本地文件协议）。
3. 把 `codex-workspace/AGENTS.md` 交给 Codex 作为项目规则；把 `muse-监工指令.md` 内容贴进 Muse 的固定指令 / Goals；WorkBuddy 窗口开始时读 `workbuddy-workspace/AGENTS.md`。

## 起步建议（先小后大）

- 第 1 周：1 个任务、1 个 WorkBuddy 窗口、手动推进（你复制粘贴指令也行），只验证 `PLAN → TASK → out → REVIEW` 这条链路。
- 跑顺后再加窗口到 5~6 个，再让 Muse 开定时检查。
- 每轮结束在 `shared/out/` 留档，方便回溯。

## 约定

- `PLAN.md` 只有 Codex 能改；`TASK-N.md` 只有 Muse 能改；`out/` 只有 WorkBuddy 写。
- 所有文件用 UTF-8、Markdown。
- 不确定的信息写「不确定」，不许编造。
