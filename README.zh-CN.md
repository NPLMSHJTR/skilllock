# skilllock

[English](README.md) | [简体中文](README.zh-CN.md)

**Agent Skills 的锁文件（Lockfile）：锁定不可变版本、校验逐字节哈希，拒绝未知改动。**

[![CI](https://github.com/NPLMSHJTR/skilllock/actions/workflows/ci.yml/badge.svg)](https://github.com/NPLMSHJTR/skilllock/actions/workflows/ci.yml)
![python](https://img.shields.io/badge/python-3.9%2B-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen)
![spec](https://img.shields.io/badge/spec-v1-blue)

如今安装一个 Agent Skill 通常只是拉取 `main` 分支，三个月后内容可能面目全非。`skilllock` 通过 `skilllock.toml` 将每个 Skill 锁定到具体的 Git Commit SHA，并记录目录哈希与逐文件 SHA-256，在智能体加载前严格校验内容：哪怕只被追加一行指令或磁盘多出一个未登记的 `EXTRA.md`，都会直接拒绝执行（返回退出码 `1`）。

```console
$ skilllock verify

FAIL csv-profile
       content differs: SKILL.md
       directory hash mismatch: lockfile says sha256:fb14b80e9c43…,
                                content hashes to sha256:4a80e433e2c4…

0/1 verified
```

## 操作工作流与流程图

```mermaid
flowchart LR
    A["1. 统一换行符为 LF<br/>(.gitattributes: * text=auto eol=lf)"] --> B["2. 锁定 Commit SHA 与文件哈希<br/>(skilllock lock --source ... --revision SHA)"]
    B --> C["3. 查看锁定摘要<br/>(skilllock show)"]
    C --> D["4. 使用前 / CI 中强校验<br/>(skilllock verify & skilllock check)"]
    D -->|内容篡改或出现未登记文件| E["拦截并失败退出 (exit 1)"]
    D -->|哈希完全一致| F["允许智能体安全加载 (exit 0)"]
```

## 安装与常用工作流命令

```bash
pipx install git+https://github.com/NPLMSHJTR/skilllock
# 或源码零依赖运行（Python 3.9+）：
git clone https://github.com/NPLMSHJTR/skilllock && cd skilllock && python -m skilllock --help
```

> **前置要求**：在项目根目录 `.gitattributes` 中配置 `* text=auto eol=lf`，避免 Windows `CRLF` 与 Linux `LF` 换行符差异被误判为内容篡改（详见 [spec/lockfile-v1.md](spec/lockfile-v1.md)）。

```bash
# 1. 锁定 Skill 到指定 Commit SHA（拒绝 main 等浮动分支名）
skilllock lock --source github:owner/repo --revision <full-sha>

# 2. 校验磁盘文件是否与锁文件完全一致
skilllock verify

# 3. 同时校验内容哈希与依赖约束（适合 CI 门禁）
skilllock check

# 4. 汇总展示当前锁定清单
skilllock show
```

退出码：`0` 通过；`1` 校验失败或锁文件非法；`2` 用法错误或缺失 `skills/` 目录。

## 设计原则与格式规范

- **目录哈希 + 逐文件哈希并存**：目录哈希可由 `find . -type f | sort | xargs sha256sum | sha256sum` 手工复现，同时还能精确指明是哪个文件被篡改。
- **拒绝分支名与任意安装 URL**：不下载、不执行安装脚本，只做静态落盘校验，避免供应链注入。
- 完整格式规范见 [spec/lockfile-v1.md](spec/lockfile-v1.md)，威胁模型见 [docs/why.md](docs/why.md)。

## 开源协议

MIT，详见 [LICENSE](LICENSE)。
