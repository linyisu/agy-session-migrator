[English](README.md) | [简体中文](README.zh-CN.md)

# Antigravity Session Migrator

一个零第三方依赖的轻量级迁移工具，用于将 **Antigravity CLI**（`agy`）的对话与 Agent 会话迁移到 **Antigravity 桌面端**，支持 Windows、macOS 和 Linux。

---

## 特性

- **跨平台**：仅使用 Python 标准库，原生支持 Windows、macOS 和 Linux。
- **交互式界面 & 一键模式**：支持交互式 TUI 选择项目与会话，也支持 `--auto` 非交互模式一键全迁。
- **自动打包 Subagent**：子 Agent 的对话轨迹会自动随父会话一起迁移。
- **实时同步桌面端**：直接注入正在运行的 Antigravity 桌面端语言服务并更新本地 SQLite 索引。
- **安全无损**：
  - 不会修改或删除 `~/.gemini/antigravity-cli` 下的任何原始文件。
  - 支持识别 `default-cli-project`（CLI 默认项目），也支持跳过空/损坏会话。

---

## 环境要求

- **Python**：3.8 及以上
- **Antigravity CLI**（`agy`）：已安装并登录
- **Antigravity 桌面端**：可选（桌面端开着时会实时注入侧边栏，没开时直接离线写入磁盘，下次打开桌面端即可看到）
- **无第三方依赖**：纯 Python 标准库即可运行

---

## 使用方式

先确保 **Antigravity 桌面端**已经启动，然后在终端运行：

```bash
python migrate_agy_sessions.py
```

或者使用非交互模式，一键自动迁移全部 CLI 会话：

```bash
python migrate_agy_sessions.py --auto
```

---

## 交互操作说明

### Step 1：选择目标项目
- <kbd>↑</kbd> / <kbd>↓</kbd> 或 <kbd>k</kbd> / <kbd>j</kbd>：上下移动光标
- <kbd>Page Up</kbd> / <kbd>Page Down</kbd>：翻页
- <kbd>Enter</kbd>：进入选中的项目（光标在 `[ < Exit Application ]` 时退出）
- <kbd>Esc</kbd> / <kbd>q</kbd>：退出程序

### Step 2：选择要迁移的会话
- <kbd>↑</kbd> / <kbd>↓</kbd>：上下移动光标
- <kbd>Space</kbd> / <kbd>Enter</kbd>：勾选或取消当前会话
- <kbd>a</kbd>：全选 / 取消全选当前列表
- <kbd>c</kbd>：确认并开始迁移
- <kbd>Esc</kbd> / <kbd>b</kbd>：返回上一步（项目选择）
- <kbd>q</kbd>：退出程序

---

## 可选参数

默认使用标准路径（`~/.gemini/antigravity-cli`、`~/.gemini/antigravity`、`~/.gemini/config`），也可以按需覆盖：

```bash
python3 migrate_agy_sessions.py --cli-dir /custom/path/antigravity-cli --app-dir /custom/path/antigravity --config-dir /custom/path/config
```

| 参数 | 说明 | 默认值 |
|---|---|---|
| `--cli-dir` | Antigravity CLI 数据目录 | `~/.gemini/antigravity-cli` |
| `--app-dir` | Antigravity 桌面端数据目录 | `~/.gemini/antigravity` |
| `--config-dir` | Antigravity 配置目录 | `~/.gemini/config` |
| `--auto` | 非交互模式：自动迁移匹配项目的全部会话 | `false` |
| `--project` | `--auto` 模式下指定目标项目 ID 或名称 | `default-cli-project` |

---

## 运行测试

```bash
pytest
```
