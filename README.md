# victor-skill

Victor 的个人 Codex Skill，结合背景和协作习惯辅助学习、科研写作、课程汇报、工具操作与生活决策。技能名称为 `victor-skill`，可通过 `$victor-skill` 指定使用。

最近整理：2026-11-30。此次结合本机可读取的 11 月对话、归档会话及旧 ChatGPT 导出更新；仓库只保存提炼后的资料与规则。

## 主要偏好

- 先给结果，简洁且要点完整；学习讲义与论文按理解需要展开。
- 从原理讲清问题，术语配具体例子，讲题说明“怎么想到”。
- 在现稿、已有决定和老师要求上继续，交付后核对真实成果。
- 尚未决定时比较方案；确定方案后继续执行。
- 课程汇报让讲稿、PPT 与脱稿提示相互对应。
- 文件默认保存到本地或指定位置；Obsidian 与提醒按任务要求处理。

## 文件结构

```text
skills/victor-skill/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── how-to-respond.md             协作、讲解、交付与工具偏好
    ├── victor-profile.md             带日期的个人背景与项目
    ├── writing.md                    作业、论文、格式与课堂汇报
    ├── research-and-technical.md     读论文、实验分析与技术方案
    └── notes-and-planning.md         学习笔记、排期与复盘
```

入口只保留共用偏好与路由，各参考文件按任务读取。

## 本地安装或同步

在仓库根目录执行以下命令，将技能复制到用户级目录。已有本地版本时先核对差异，保留尚未同步的有效更新。

```sh
skill_root="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skill_root/victor-skill"
cp -R skills/victor-skill/. "$skill_root/victor-skill/"
```

## 维护原则

本次明确要求优先于历史偏好。个人事实保留自述日期，旧计划和运行状态使用时核实；单次角色、字数、键位、审稿轮数与检测率目标不转成全局规则。

将个人事实写入个人资料，将互动和交付偏好写入对应参考文件。同步前核对本地与远端，避免覆盖另一侧的有效更新。

公开仓库保留协作必要的信息，不收录凭据、身份号码、精确住址、聊天原文、私聊链接或不必要的私密细节。
