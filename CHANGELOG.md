# CHANGELOG

## [Unreleased]

### 变更

- `data/profile` 子仓更新：`zed/settings.json` 镜像新增 591ll（星枢无极）provider（24 模型，key 存 OS keychain），主力模型随本机同步为 zai GLM 5.3 Flash，`agent_servers` 补 pi-acp；`zed/README.md` 同步
- 拆分 AGENTS 与 CONTRIBUTING：新增 `CONTRIBUTING.md` 收子模组操作流程与提交指针；`AGENTS.md` 删子模组表（正本在 README）与操作规范，只留领域认知与边界；`data/journal`、`data/profile`、`data/roadmap` 三子仓同步拆分，指针同步更新
- `AGENTS.md` 新增认知段：核心循环 session → 找偏离细节 → 修 harness；目标为创始人原话，三级判据（假设入档 / 暂时在位 / 证伪退位），五格落位与好坏标准
- `data/journal`、`data/profile`、`data/intention`、`data/insight`、`data/roadmap`、`data/brochure` 六仓 `AGENTS.md` 冷启动（profile、roadmap 为合并不覆盖），指针同步更新


## Unreleased

### 变更

- 实验室子模块改名：`examples/default` → `examples/quanttide-agent-lab`（仓 quanttide-laboratory-of-agent-engineering → quanttide-agent-lab）


### Added
- 更新 `apps/qtcloud-agent` 子模块：studio/v0.1.1 重发——`PROVIDER_BASE_URL` 落仓库级变量、回退值改指 `qtcloud-agent-prod`；原回退值是模板带入的机密云地址 `qtcloudret-prod`（实证为 qtcloud-secret-prod 的 trigger URL，**不是** qtcloud-agent 旧函数，未删）；pubspec/CHANGELOG/tag 三处同笔到 0.1.1。实测发现：studio web 版运行时崩在 `Platform._environment`（dart:io 上 web），repositories 直读本地文件、从未调 provider——地址切换对当前运行时无效，接 HTTP 是待办开发
- 更新 `apps/qtcloud-agent` 子模块：provider 惯例初始化并上线——Dockerfile、组件 CHANGELOG（provider 0.1.0 / studio 0.1.0）、fc.tf（FC 3.0 容器 + 数据桶最小读写）、deploy-provider 流水线（vet/test 门禁 → ACR → terraform apply）；OSS 凭证链兼容 FC 角色注入 `ALIBABA_CLOUD_*`（含 STS token）；按 auth/qtclass 惯例补仓库级 `ALIYUN_ACCESS_KEY`（org 级那把已失效，Init 报 InvalidAccessKeyId）；发 `provider/v0.1.0`，线上 `/health`、`/api/agents`、`/api/sessions` 全 200，deploy-studio 回退地址改指新函数
- 更新 `docs/gallery` 子模块：WorkBuddy 提审流程固化成工具链 `mcp/workbuddy-submit.py`（pack/submit/status/credential 四命令；pack 与 status 实跑验证），文章与索引补工具链入口
- 更新 `apps/qtcloud-agent` 子模块：配置 `release-cli` CI（`cli/*` tag 触发，版本与 CHANGELOG 校验 → fmt/test/clippy 严格门禁 → 三平台二进制挂 Release → 推 crates.io），发布首个 alpha `cli/v0.1.0-alpha.1`
- 更新 `apps/qtcloud-agent` 子模块：新增 `src/cli/docs/user-guide/session-audit.md`，写清 session audit 的用法、扫描范围、六类命中、退出码、实测数据与三个盲区
- 更新 `apps/qtcloud-agent` 子模块：`session list` 扩到 dsh / pi / opencode / hermes 四家存储，新增 `session show`（按 id 看会话详情）与 `session audit`（只读扫描敏感串，命中即退出码 1）；`registry status` 判据收紧——未知 agent 单列「无法比较」、文件名按 stem + 扩展名族对齐、本地自定义汇总一行；补 6 个单元测试
- 更新 `apps/qtcloud-agent` 子模块：CLI 命令面收敛——`status` → `registry status`，删 `dsh` 命令，新增 `session list`（按会话记录时的 cwd 判定归属，默认筛当前目录）；退出码立起来（0 有结果/一致、1 无匹配/有差异、2 用法错、3 数据源读不到）；注册中心默认路径修正为 `data/profile/default/agents`（CLI 与 provider 两处）
- 更新 `data/library` 子模块：新增 Clean Session Curate 会话脱敏调研（目标目录归属可证、Capsule 匿名化七项、路径残留清扫与打包，可考虑接入智能体云）
- 更新 `examples/quanttide-agent-lab` 子模块：新增 session-scrub 实验（clean-session-curate 全流程实测、七项匿名化效果、密钥漏网与二次自查）与脱敏产物数据 `data/session-scrub/`
- 更新 `examples/quanttide-agent-lab` 子模块：新增 pi-session-scrub 实验（pi 会话接入清洗流水线、Capsule 数组内路径盲区、第二道清扫拦下 1014 处身份与部署信息）与脱敏产物数据 `data/pi-session-scrub/`
- 更新 `data/context` 子模块：新增 `profile/STATUS.md`（14 份 SKILL 的分档清单、已知不一致与复核命令）
- 更新 `data/context` 子模块：新增 `profile/skills/`（14 份技能 68 文件，源自 hermes 备份，入仓前已脱敏）
- 更新 `data/profile` 子模块：Zed / Hermes 镜像本机运行时配置（MiMo 按量付费 API 与 Token Plan 分列为两个 provider，补 StepFun 接入）
- 更新 `data/library` 子模块：新增 Vicoa 介绍（开源 AI 编排器：多智能体并行编排、统一指挥台、多端协同与通知、BYO-key）
- 更新 `data/profile` 子模块：新增 `contexts/asset-init.jsonl`（裁剪后的资产初始化原始对话记录）
- 注册子模块：`docs/bylaw`（智能体工程章程，quanttide-bylaw-of-agent-engineering）
- 注册子模块：`docs/handbook`（智能体工程手册，quanttide-handbook-of-agent-engineering）
- 注册子模块：`docs/specification`（智能体工程标准，quanttide-specification-of-agent-engineering）
- 注册子模块：`docs/essay`（智能体工程札记，quanttide-essay-of-agent-engineering）
- 注册子模块：`docs/gallery`（智能体工程案例集，quanttide-gallery-of-agent-engineering）
- 注册子模块：`data/intention`（智能体工程意图，quanttide-intention-of-agent-engineering）
- 注册子模块：`data/insight`（智能体工程洞察，quanttide-insight-of-agent-engineering）
- 注册子模块：`data/brochure`（智能体工程宣传册，quanttide-brochure-of-agent-engineering）
- 注册子模块：`data/history`（智能体工程历史，quanttide-history-of-agent-engineering）
- 注册子模块：`data/archive`（智能体工程归档，quanttide-archive-of-agent-engineering）

## [v0.1.1] - 2026-05-23

### Added
- 添加 quanttide-roadmap-of-agent-engineering 子模块

## [v0.1.0] - 2026-05-22

### Added
- 项目初始化
- 添加 qtcloud-agent 应用子模块
- 添加 agent-toolkit 工具包子模块
