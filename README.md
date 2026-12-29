# mcvc —— 以区块为单位的 Minecraft 存档版本控制

类似 Git，但最小版本化单元是 Minecraft 区块（chunk，16×256×16 区域）。存档解析
由 [save_parser](../save_parser) 提供，本仓库只做版本控制。

## 构建

```bash
cmake -S . -B build        # 需要 ../save_parser（或 -DMCVC_SAVEPARSER_DIR=...）
cmake --build build -j
ctest --test-dir build --output-on-failure
```

产物：`build/mcvc`（命令行工具）。

## 快速上手

在存档根目录（含 `level.dat` 或 `dimensions/`）执行：

```bash
mcvc init                 # 创建 .mcvc
mcvc status               # 暂存/未暂存/未跟踪的区块
mcvc add                  # 暂存全部变更（或 mcvc add minecraft:overworld/0/0）
mcvc commit -m "初始快照"
mcvc log --oneline
```

## 命令

| 命令 | 说明 |
| --- | --- |
| `init [path]` | 初始化仓库，默认分支 `main` |
| `status [--refresh]` | 工作区/暂存区/HEAD 三层比较 |
| `add [chunk...] [--refresh]` | 暂存区块（不传参=全部） |
| `commit -m <msg>` | 提交暂存区 |
| `log [--oneline]` | 提交历史 |
| `diff [--staged] [--blocks] [--refresh]` | 区块/方块级 diff |
| `checkout <rev> [-b name] [--force]` | 回滚/切换存档（重写 .mca） |
| `branch [-l] [name [start]]` | 列出/创建分支 |
| `show <rev>` | 查看提交 |

## 设计

- 对象库（`objects/`，SHA-256 内容寻址）：`blob`（区块 NBT 字节）、`tree`（快照）、`commit`。
- 索引（`index`）、引用（`refs/heads/*` + `HEAD`），支持多分支。
- 两层变更检测缓存（`wtree-cache`）：文件级按 mtime+size 跳过，区块级按时间戳+位置项增量重哈希。
