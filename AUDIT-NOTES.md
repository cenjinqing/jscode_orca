# 备份备注（Orca）

> 本文件由备份流程添加，记录来源、审计结论与风险点，不代表安全背书。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/stablyai/orca |
| 备份仓库 | https://github.com/cenjinqing/jscode_orca |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | 166,826（2026-12-09 查询） |
| 仓库体积 | 约 4,528.8 MB（4.4 GB） |
| 规模 | 约 24,900 个分支、约 1,300 个 tag（fork 已完整复制） |

## 审计结论

**未发现后门或恶意代码**，原样备份，未改动上游任何代码。

已核查：package.json 脚本、postinstall 行为、`.husky` 钩子、60 个 CI 工作流、遥测目录、外发域名。

postinstall 为本地构建动作（workspace 打包 + 原生依赖重建），`prepare` 为 husky 安装 git 钩子，均属常规开发流程。

## 已知风险：内置遥测（PostHog）

该应用集成了 **PostHog 遥测**（`src/main/telemetry/posthog-transport.ts`、`posthog-client-start.ts`），并带 consent 同意机制、写入限流（burst-cap）与事件采样。

关闭方式（任选其一）：

```bash
DO_NOT_TRACK=1            # 环境变量，代码中有 14 处引用
```
或在应用设置中关闭使用数据上报。

## 用途与要点

- 用自己的订阅批量驱动编码 agent（如 Claude Code），多个 agent 并行排队干活
- Electron 桌面应用 + CLI + 移动端，仓库含 macOS/iOS/Android/Windows 构建配置
- 体积与分支数极大，首次克隆或同步会比较慢

## 审计局限

仓库 4.4 GB、2.49 万分支，**未能全量静态扫描**；本次为关键文件与关键路径抽审（安装脚本、遥测模块、CI 配置、依赖清单），历史提交未逐一审查。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**（分支极多，同步耗时较长）；本地同步：

```bash
git remote add upstream https://github.com/stablyai/orca.git
git fetch upstream && git merge upstream/main
```
