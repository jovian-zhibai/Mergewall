# Mergewall

[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![CI](https://github.com/jovian-zhibai/Mergewall/actions/workflows/ci.yml/badge.svg)](https://github.com/jovian-zhibai/Mergewall/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/mergewall)](https://pypi.org/project/mergewall/)

**AI 合并治理运行时 — 阻止高风险 AI 生成代码进入生产环境。**

Mergewall 不是代码审查工具。它是一个治理运行时，位于 AI 编写的代码和生产分支之间。分析每个 PR diff，评估风险，执行策略，必要时阻断合并。

## 为什么选择 Mergewall？

| 痛点 | Mergewall 方案 |
|---|---|
| AI 写 30-60% 代码，没人认真审查 | 确定性风险守卫捕获密钥、认证绕过、危险依赖 |
| 建议性审查工具被忽略 | GitHub Checks API 在风险过高时阻断合并 |
| "LGTM" 文化让 Bug 通过 | 策略引擎按目录强制执行团队规则 |
| 缺少合规审计追踪 | JSONL 审计日志记录每次治理决策 |

## Mergewall + RevHive

Mergewall 负责**强制治理**（阻断高风险合并），[RevHive](https://github.com/jovian-zhibai/RevHive) 提供**建议性审查**（多 Agent 代码质量分析）。两者互补。

## 风险分类

Mergewall 检测 6 类高价值、高影响风险：

| 类别 | 检测内容 | 置信来源 |
|---|---|---|
| **密钥泄露** | AWS 密钥、GitHub token、私钥、JWT | 确定性规则 |
| **认证绕过** | 删除认证装饰器、新增绕过标志 | 确定性规则 |
| **权限提升** | `is_superuser=True`、通配权限 | 确定性规则 |
| **API 契约破坏** | 删除公开函数、修改函数签名 | 确定性规则 |
| **危险依赖** | 版本降级、版本未锁定 | 确定性规则 |
| **影响范围** | 大改动、共享模块被修改 | 确定性规则 |

核心路径零误报：所有守卫均为确定性正则/模式匹配。LLM Agent 仅作为模糊场景下的可选确认能力。

## 快速开始

```bash
pip install mergewall
mergewall init          # 生成默认配置
mergewall demo          # 体验治理流程（无需 API Key）
mergewall govern --diff HEAD~1   # 真实治理分析
mergewall audit         # 查看审计日志
```

开发环境：

```bash
git clone https://github.com/jovian-zhibai/Mergewall.git
cd Mergewall
pip install -e ".[dev]"
```

## CLI 命令

```bash
mergewall init                              # 生成 .mergewall.yml
mergewall demo                              # 治理演示（无需 API Key）
mergewall govern --diff HEAD~1              # 治理分析（阻断时退出码为 1）
mergewall govern --diff HEAD~1 --format json    # JSON 输出
mergewall govern --diff HEAD~1 --format sarif   # SARIF 输出（GitHub Code Scanning）
mergewall govern --diff HEAD~1 --output report.md  # 保存报告
mergewall audit                             # 查看审计日志
mergewall review --file src/main.py         # 遗留审查模式
```

输出格式：`markdown`（默认，面向人工阅读）、`json`（机器可读）、`sarif`（GitHub Code Scanning）。`govern` 支持三种格式；遗留的 `review` 命令支持 `markdown` 与 `json`。

### 退出码

| 退出码 | 含义 |
|---|---|
| 0 | 治理结果为 ALLOW、WARN 或 REQUIRE_APPROVAL；无变更；或 audit / demo 命令正常结束 |
| 1 | 合并决策为 BLOCK；git diff 命令失败；报告写入失败；或审查超时 |

CI 可直接以 `govern` 的退出码作为门禁：非零表示阻断决策或运行时错误，而不是普通告警。

## GitHub Actions 集成

```yaml
# .github/workflows/governance.yml
name: Mergewall Governance
on: [pull_request]
jobs:
  govern:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      checks: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: jovian-zhibai/Mergewall@v0.1.0
        with:
          diff-ref: origin/${{ github.base_ref }}
          format: sarif
      - uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: results.sarif
```

在分支保护设置中启用 "Require status checks to pass"，检查才会真正阻断合并。

## Pre-commit 钩子

在每次提交前运行治理检查：

```bash
# 一次性安装钩子
mergewall hook-install

# 之后每次 git commit 自动运行治理检查
git commit -m "fix: update auth logic"
```

临时跳过钩子：

```bash
SKIP=mergewall git commit -m "wip: checkpoint"
```

卸载：

```bash
rm .git/hooks/pre-commit
```

## 配置

```bash
mergewall init  # 生成初始 .mergewall.yml
```

详细配置参见 [英文 README](README.md#configuration)。

## 策略模板

| 模板 | 场景 |
|---|---|
| `starter.yml` | 最小化 — 仅阻断 CRITICAL |
| `strict.yml` | 严格 — score>30 审批，>60 阻断 |
| `fintech.yml` | 金融 — 认证变更需 security-team 审批 |
| `monorepo.yml` | 单仓 — 按目录分级 |
| `opensource.yml` | 开源 — 外部贡献者严格审查 |

## 自定义守卫

在 `.mergewall.yml` 中定义基于模式的自定义风险守卫：

```yaml
custom_guards:
  - name: "no-console-log"
    pattern: "console\\.log\\("
    file_pattern: "*.js"
    level: "low"
    message: "合并前移除 console.log"
```

## 阻断与降噪

检查只有在仓库分支保护中将其列为**必需状态检查**时才会阻止合并；未启用该设置时，BLOCK 结果仅作提示，不会阻断合并。

在把该检查注册为必需状态检查之前，先在真实仓库上确认四种状态下的行为：存在发现项、运行被跳过、运行超时、检查被旁路。跳过或超时的检查不应静默放行高风险合并。

为减少误报，用 `file_pattern` 限定自定义守卫范围，并通过 `path_rules` 与 `threshold_rules` 按目录和风险分级，而不是直接关闭守卫。每条发现都附带类别、等级和修复建议，供评审者参考。

## 可选 LLM 后端

确定性守卫与 `govern` 命令无需任何 LLM API Key 即可运行；LLM 后端仅作为模糊发现项的可选增强。

| 服务商 | 模型 | 预设名 |
|---|---|---|
| MiMo（小米） | `mimo-v2.5-pro` | `mimo`（默认） |
| OpenAI | `gpt-4o` | `openai` |
| DeepSeek | `deepseek-chat` | `deepseek` |
| Anthropic | `claude-sonnet-4-20250514` | `anthropic` |
| Qwen | `qwen-plus` | `qwen` |
| GLM | `glm-4` | `glm` |
| Kimi | `kimi` | `kimi` |

设置 `LLM_MODEL` 为预设名即可自动配置。

## 项目结构

```
server/              # 可选治理服务（FastAPI，optional extra）
examples/            # 示例评审脚本
docs/                # 文档站点（GitHub Pages）
templates/           # 策略模板 + PR 评论模板
action.yml           # 可复用 GitHub Action
Dockerfile           # 容器镜像
pyproject.toml       # 构建配置 + 可选 extras

src/mergewall/
  diff/              # Diff 解析器
  risk/              # 风险引擎 + 6 个确定性守卫
    guards/          # 密钥、认证、权限、API、依赖、影响范围守卫
    plugin.py        # 自定义守卫加载器
  policy/            # 策略引擎（路径规则、阈值、校验）
  enforcement/       # GitHub Checks API + PR 评论模板
  audit/             # JSONL 审计日志
  memory/            # 模块级风险历史
  output/            # SARIF 输出（GitHub Code Scanning）
  agents/            # 遗留审查 Agent（来自 RevHive）
  graph/             # 遗留 LangGraph 工作流（来自 RevHive）
  utils/             # 共享工具
  config.py          # 配置加载器
  demo.py            # 治理演示
  main.py            # CLI 入口
tests/               # 128 测试
```

## License

MIT — 详见 [LICENSE](LICENSE)。
