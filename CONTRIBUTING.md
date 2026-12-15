# 贡献指南

感谢帮助构建可解释的离线暖通水力工具。

1. 先阅读 `docs/MODELS.md`、`docs/DECISIONS.md` 和覆盖矩阵，避免重复修改同一核心模型。
2. 模型/算法代码在 `src/openhydronet/`；界面在 `web/src/`；桌面在 `desktop/`。图形坐标不得进入计算内核。
3. 新设备提交公式、单位、符号、适用范围、数据来源与独立解析/参考验证。不得通过偷偷修改输入或放松误差门槛使测试通过。
4. 每个修复添加回归测试；提交前运行 Python 测试、命令测试、前端构建及真实界面 E2E。界面修改检查截图。
5. 只提交有权再分发的原创代码/数据；不提交 `.local/`、私人路径、原参考文档、真实工程、凭据或厂家未授权数据。
6. 行为变更更新用户手册、模型说明、验证记录和状态；未实现不能填“完成”。
7. 公开贡献默认按 Apache-2.0 提交，不要求转让版权。尊重不同经验背景的用户，使用可理解的中文问题说明。

## 协作流程（Fork + Pull Request）

1. **先查重与讨论（Issue 优先）**：Issue、PR 与 CI 均以 GitHub 主仓库（`wangzhichao-jpg/OpenHydroNet`）为准（Gitee 镜像仅作只读同步与国内拉取，PR 请统一提交至 GitHub）。缺陷修复、小改进与文档修改请先搜索已有 Issue（含已关闭），新建或认领 Issue 经负责人确认后开工；新功能或较大改动请先开 Issue 讨论需求，达成一致后再通过 PR 提交规范（`docs/specs/SPEC-NNN-*.md`）与任务卡（`docs/tickets/`，编号由负责人统一分配）。安全漏洞请勿公开提 Issue，见 `SECURITY.md`。
2. **本地身份与远端配置**：使用自己的 Git 姓名与邮箱提交（推荐使用 GitHub noreply 邮箱），勿沿用 `AGENTS.md` 中的负责人专用邮箱。在 GitHub Fork 主仓库后，将 `origin` 指向个人 Fork，`upstream` 指向官方主仓库（建议执行 `git remote set-url --push upstream no_push` 防止误推）；勿运行负责人专用的 `tools/push-remotes.sh` 及打包/发布脚本。
3. **分支开发与本地自检**：开工前从 `upstream/main` 快进同步本地 `main`，再新建独立功能分支（命名如 `fix/...`、`feat/...`、`docs/...`、`test/...`），一条分支只做一件事，勿直接在 `main` 上提交。遵循 TDD 与 `AGENTS.md` 中的技术规则；新增前端功能写成独立模块/组件挂载，不继续加大 `web/src/App.tsx`。提交前运行 `pytest -q`、`npm run test:commands`、`npm run build`、`npm run format:check`；涉及界面修改时运行对应 Electron E2E（单次仅运行一套）并核对 `artifacts/` 截图；涉及计算修改时核对标准算例基准值与残差。逐个文件 `git add <路径>` 暂存并核对 `git diff --cached`，保持 LF 换行，单次改动过大（超过约 3000 行）时拆分 PR。
4. **推送与 PR 审查**：将功能分支推送到个人 Fork（`git push -u origin <分支>`），在 GitHub 向 `wangzhichao-jpg/OpenHydroNet` 的 `main` 发起 Pull Request，正文写明关联 Issue、改动原因与内容、验证环境与命令结果、数值影响、文档同步情况以及依赖变更（新增或升级依赖须先经负责人同意）。首次贡献者的 PR 需由负责人在页面批准后运行 CI（Ubuntu / Windows）。审查意见请在同一分支追加提交更新，勿对已推送的 PR 分支强制推送。版本号、标签、Release 与 Gitee 同步均由负责人统一执行。

仓库：GitHub `wangzhichao-jpg/OpenHydroNet`，Gitee 镜像 `bigtaurus/OpenHydroNet`。开发技术规范见根目录 `AGENTS.md`（其中负责人机器专用条款除外），术语见 `GLOSSARY.md`。
