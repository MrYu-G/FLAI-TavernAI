# FLAI TavernAI

一个自托管的 AI 酒馆 / 角色扮演应用：不止能聊天，还能让 AI 帮你**创建和完善角色与世界书**——先规划、你审批、再执行，每一步都可控。

前端 Vue + Vite，后端 Express + Node 24（`node:sqlite`），数据保存在本地，不依赖云服务。

<!-- 截图占位：建议在此处放一张聊天界面截图和一张 AI 工作台截图 -->

## 为什么做这个

传统酒馆类工具擅长“聊”，但角色卡、世界书、状态栏这些资产全靠手写，越写越累。FLAI TavernAI 把 AI 放进创作环节：

- **AI 完善助手（角色 / 世界书）**：用自然语言描述你想要的角色或设定，助手通过工具逐步搭建草稿。支持 **Plan 模式**——先跑一次只读规划生成分步计划，你可以逐步勾选、改写步骤、追加要求，确认后才执行；执行阶段维护步骤台账，未落实的步骤会被拦下，不会偷偷漏做。
- **状态栏模板系统**：类型化变量（数值条 / 计数 / 文本 / 列表）、40+ 过滤器、安全表达式（纯 AST 求值，不执行 JavaScript）、条件分支与循环、按钮动作和内置主题。模板语法只有一份定义，编辑器速查、AI 工具说明与渲染器实现由测试保证不漂移。
- **记忆 Agent**：每轮回复后由模型整理长期记忆（检索 / 记录 / 修正 / 合并 / 失效 / 置顶），供应商不可用时自动回退规则提取，不会因为模型挂了就丢记忆。
- **NPC 管理 Agent**：自动同步与 AI 整理出可执行的角色阵容变更计划，逐项开关，未勾选的操作在写入前被拒绝。
- **对话可靠性**：最后一条回复可重新生成并保留候选翻页；编辑用户消息后重跑只产生一份恢复点；正则规则支持 `display` 作用域（仅显示时替换）。
- **扩展 JS 沙箱**：角色扩展脚本可读写状态变量、插入文本、响应状态与按钮事件，但够不到 DOM、cookie 与同源网络。

## 快速开始

需要 **Node.js 24**（仓库根目录有 `.nvmrc`）。

```bash
git clone https://github.com/MrYu-G/FLAI-TavernAI.git
cd FLAI-TavernAI

# 安装依赖（前后端各一次）
cd backend && npm ci && cd ..
cd frontend && npm ci && cd ..
```

配置后端环境变量：

```bash
cp backend/.env.example backend/.env
# 编辑 backend/.env，把 APP_SECRET 改成一段随机字符串
```

分别启动后端和前端（两个终端）：

```bash
cd backend && npm run dev    # http://127.0.0.1:3001，健康检查 /api/health
cd frontend && npm run dev   # http://127.0.0.1:5173
```

打开 http://127.0.0.1:5173 ，在设置里填入你的模型供应商配置（接口地址、密钥、模型），即可开始创建角色和聊天。

### Windows 一键启动（局域网访问）

装好依赖后，双击根目录的 `start-lan.bat`：它会拉起后端（3001）和前端（5173，监听 `0.0.0.0`），并打印局域网地址，同一 Wi-Fi 下的手机也能打开。保持两个命令行窗口不要关。

> 提醒：局域网模式下同一网络内的人都能访问这个实例，不要在不可信的网络里开启。

## 数据与备份

- 角色、世界书、对话等数据保存在 `backend/data`，上传文件在 `backend/uploads`，备份时把这两个目录一起拷走即可。
- 后端提供恢复脚本：`cd backend && npm run backup:restore`。
- `.env` 里有 `APP_SECRET`，不要提交到仓库，也不要分享给别人。

## 开发

```bash
cd backend && npm test          # 后端测试（编码检查为 pretest）
cd frontend && npm run build    # 前端构建
cd frontend && npm run test:unit
node scripts/check-encoding.mjs # 文本/源码编码检查
```

项目结构：

```text
frontend/   Vue + Vite 前端
backend/    Express + node:sqlite 后端
shared/     前后端共享定义（如状态栏模板语法）
docs/       设计与升级文档
packaging/  Windows 打包
scripts/    启动、打包与检查脚本
```

参与开发前请先读 [AGENTS.md](AGENTS.md)（本仓库也由 AI Agent 维护，里面有安全与验证约定）。面向用户的变更记录在 [CHANGELOG.md](CHANGELOG.md)。

## 状态

当前版本 0.2.0，仍在快速迭代中，接口与数据格式可能变化。升级前建议先备份 `backend/data` 与 `backend/uploads`。

## 许可

本仓库暂未声明开源许可。在添加 LICENSE 之前，默认保留所有权利；如需使用或分发，请先联系作者。
