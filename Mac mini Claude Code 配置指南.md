# Mac mini Claude Code 配置指南：訏轩第一阶段 AI 学习记录

---

## 1. 为什么我要配置 Claude Code

我是訏轩，正在跟着姜老师学习 AI 项目开发。

配置 Claude Code 的目的不是单纯装一个工具，而是为了以后能做这些事：

- **项目资料整理**：把学习过程中的内容整理成结构化文档；
- **Agent / Workflow 测试**：在真实项目文件夹里测试 AI 工作流；
- **代码辅助修改**：让 Claude Code 帮我读懂代码、提出修改建议；
- **Markdown 文档沉淀**：把每次学习的过程写成可以复习的文档；
- **阶段性汇报**：整理成可以向姜老师汇报的学习记录。

这也是我建立**个人 AI 学习力资料库**的第一步。

---

## 2. 本次配置完成了什么

| 配置项 | 状态 |
|--------|------|
| 在 Mac mini 上安装并启动 Claude Code | ✅ 完成 |
| 建立 Claude Code 多模型切换工具 | ✅ 完成 |
| 配置 N1N API Key，当前可正常使用 | ✅ 完成 |
| 配置 ccn1n、ccrun、ccnow 等快捷命令 | ✅ 完成 |
| 解决 Auth conflict 冲突问题 | ✅ 完成 |
| DeepSeek API Key 配置 | ⏳ 暂缓（Key 暂时没有） |

**说明：**
- 当前主力模型是 N1N，通过 `ccn1n + ccrun` 启动；
- DeepSeek 相关命令（`ccv4`、`ccds`）已保留配置文件，等拿到 Key 后再启用；
- 多模型切换工具的文件结构已建立在 `~/.claude-models/` 目录下。

---

## 3. 当前常用命令说明

| 命令 | 作用 | 当前是否推荐使用 | 注意事项 |
|------|------|-----------------|----------|
| `ccn1n` | 加载 N1N 的 API Key 和环境变量 | ✅ 推荐，每次启动前先执行 | 必须在 ccrun 之前执行 |
| `ccrun` | 启动 Claude Code（屏蔽冲突的 ANTHROPIC_API_KEY） | ✅ 推荐，配合 ccn1n 使用 | 实际执行的是 `env -u ANTHROPIC_API_KEY claude` |
| `ccnow` | 一键加载 N1N 并启动 Claude Code | ✅ 可用（根据当前配置记录推测） | 等同于 ccn1n + ccrun 的合并版 |
| `ccv4` | 加载 DeepSeek V4 环境变量 | ❌ 暂不使用 | 需要 DeepSeek API Key，当前没有 |
| `ccds` | 启动 DeepSeek 模式的 Claude Code | ❌ 暂不使用 | 依赖 ccv4，Key 到位后再用 |
| `ccoff` | 清除当前加载的模型环境变量 | ✅ 可用 | 切换模型前建议先执行，避免变量残留 |
| `cckimi` | 加载 Kimi 模型配置 | ⚠️ 仅模板，暂不代表真实跑通 | 配置文件存在，但 Kimi 接入未验证 |

**重点说明：**
- 目前最常用的组合是 `ccn1n` + `ccrun`，这是当前唯一验证可用的启动方式；
- `ccv4` 需要 DeepSeek API Key，暂时不用；
- `cckimi` 只是模板，暂时不代表 Kimi 真实跑通。

---

## 4. 我以后如何在指定项目文件夹里使用 Claude Code

### 操作步骤（Finder 访达方式）

1. 打开 **Finder 访达**，找到你要工作的项目文件夹；
2. **右键点击**该文件夹；
3. 选择 **"服务"** → **"在终端中打开"**（或直接选"在终端中打开"）；
4. 终端打开后，确认当前目录就是目标文件夹（可以用 `pwd` 命令确认）；
5. 输入 `ccn1n`，加载 N1N 环境变量；
6. 输入 `ccrun`，启动 Claude Code。

### 示例命令

```bash
ccn1n
ccrun
```

### 重要说明

> **Claude Code 在哪个文件夹里启动，就主要围绕哪个文件夹读取、创建和修改文件。**

- 启动后，Claude Code 默认的工作范围是当前目录及其子目录；
- **聊天内容不会自动保存成文件**，必须明确要求它"保存为某个 Markdown 文件"；
- 进入 Claude Code 后，建议先发这句话：

```
请先只读不改，读取当前目录结构，说明这个项目文件夹里有哪些文件，
每个文件大概是什么作用，下一步建议做什么。
```

---

## 5. 本次遇到的问题和解决过程

### 问题一：`ccnow command not found`

**原因：**
- 多模型切换工具还没有安装；
- `~/.claude-models` 文件夹不存在，快捷命令脚本也没有加载。

**解决过程：**
1. 通过脚本创建 `~/.claude-models` 目录；
2. 在该目录下创建 `deepseek-v4.env`、`n1n.env`、`shortcuts.zsh` 等文件；
3. 修改 `~/.zshrc`，在末尾加入加载快捷命令的语句；
4. 执行 `source ~/.zshrc` 使配置生效。

---

### 问题二：N1N API Key 配置后仍然报 Auth conflict

**原因：**
- Claude Code 同时检测到了 `ANTHROPIC_AUTH_TOKEN` 和 `ANTHROPIC_API_KEY` 两个环境变量；
- 两个变量同时存在时，Claude Code 会报冲突错误，无法启动；
- `ANTHROPIC_API_KEY` 可能来自 Claude Code 自己的历史凭据或 `~/.claude/settings.json`。

**解决过程：**
1. 执行 `claude /logout`，清除登录状态；
2. 检查 `~/.claude/settings.json`，找到其中残留的 `ANTHROPIC_API_KEY`；
3. 删除该残留字段；
4. 将 `ccrun` 命令改为 `env -u ANTHROPIC_API_KEY claude`，在启动时主动屏蔽冲突变量；
5. 通过 `ccn1n + ccrun` 成功启动 Claude Code。

---

### 问题三：DeepSeek API Key 暂时没有

**原因：**
- 当前还没有 DeepSeek Key；
- 低成本模型（DeepSeek V4）暂时无法使用。

**解决方案：**
- 暂时统一使用 N1N 作为主力模型；
- DeepSeek 配置文件（`deepseek-v4.env`）已保留，后续拿到 Key 后直接填入即可；
- 不影响当前学习进度。

---

## 6. 当前推荐使用流程

按照以下步骤操作，可以稳定启动 Claude Code 并开始工作：

1. 在 **Finder 访达**中进入具体项目文件夹；
2. 右键选择 **"在终端中打开"**；
3. 在终端输入：
   ```bash
   ccn1n
   ```
4. 再输入：
   ```bash
   ccrun
   ```
5. 进入 Claude Code 后，先发这句话：
   ```
   请先只读不改，读取当前目录结构，说明这个项目文件夹里有哪些文件，
   每个文件大概是什么作用，下一步建议做什么。
   ```
6. 确认 Claude Code 的分析结果后，再决定下一步让它做什么。

---

## 7. 安全注意事项

**以下事项请务必注意：**

- **不要把 API Key 发给别人**，包括截图、复制粘贴、口头告知；
- **不要在聊天窗口、微信群、文档里暴露完整 Key**；
- **不要执行 `echo $ANTHROPIC_AUTH_TOKEN`**，这会把 Key 打印到终端，可能被截图或记录；
- **不要在 `/Users/jiangdahai` 根目录直接让 Claude Code 随便操作**，范围太大，风险高；
- **进入具体项目文件夹后再启动 Claude Code**，让它的工作范围限定在项目内；
- **让 Claude Code 修改文件前，最好先要求它"只读不改"并列出计划**，确认无误后再执行。

---

## 8. 这次配置对我的意义

这次配置是我第一次完整经历 AI 工具的**配置 → 报错 → 排查 → 修复**全过程。

具体收获：

- **我学会了看终端**：不再只是复制粘贴命令，开始能读懂报错信息；
- **我理解了环境变量**：知道 `ANTHROPIC_AUTH_TOKEN` 和 `ANTHROPIC_API_KEY` 是什么，为什么会冲突；
- **我学会了定位问题**：从报错信息 → 查配置文件 → 找到根因 → 修复；
- **我开始理解 AI 工具的本质**：Claude Code 不只是聊天工具，而是可以在项目文件夹里工作的协作工具；
- **我建立了自己的工具链**：ccn1n + ccrun 是我自己配置出来的，不是别人给的现成方案。

后续我可以用这套方法：
- 整理学习资料；
- 测试 Agent 和 Workflow；
- 写说明文档；
- 做项目复盘。

**这份文档也是我个人 AI 学习力资料库的第一份沉淀。**

---

## 9. 下一步我准备做什么

- [ ] 整理 Claude Code 常用提示词（"只读不改"、"保存为 Markdown"等）；
- [ ] 整理 Cursor 使用方法，和 Claude Code 做对比；
- [ ] 整理 Dify Agent 和 Workflow 学习笔记；
- [ ] 把跟姜老师做项目的过程写成阶段性复盘文档；
- [ ] 后续尝试把这些内容整理成可以给别人讲的课程素材。

---

*文档创建时间：2026-05-17*
*作者：訏轩*
*学习阶段：第一阶段 — Claude Code 配置与入门*
