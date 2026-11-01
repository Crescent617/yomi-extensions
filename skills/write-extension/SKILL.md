---
name: write-extension
description: "给 yomi 写扩展包（extension package）的工艺：包格式、四类资源、开发验证回路、校验红线与常见坑。当用户要「写/做一个 yomi 扩展包 / 插件 / extension」「把 cron/hook/bin/snippet 打包」「扩展包怎么写」，或要把一套资源装成一个可安装可卸载的单位时使用。"
---

# 写一个 yomi 扩展包

扩展包 = 一个目录 + 一个 `ext.toml`，把多种资源（定时任务 / hook /
命令 / 提示词片段）打成**一个可安装、可卸载的单位**。安装即复制进
`extensions/<名>`，卸载按所有权精确回滚。完整契约见 `yomi doc extension`
（终端），设计见主仓 `docs/design/ext-packages.md`。

**先分清两层**：本文写的是「扩展包」（生命周期层）；`hooks/` `tools/`
两种手工目录是「外挂」（运行时层），见 `yomi doc extensions`。能打包
的用包，一次性手工的用外挂。

## 最小包

三样：`ext.toml` + 想要的资源目录 + 可选 `snippets/`。参考实现：
- 官方最小样例 `examples/extensions/demo`（cron + bin + snippet +
  通知型 hook 各一）。
- 真实包 `Crescent617/yomi-extensions/ext/memory-system`。

```
<包根>/
├── ext.toml                   # 唯一 manifest
├── snippets/*.md              # 可选：拼进 system prompt（文件名序）
├── prompts/*.txt              # 可选：cron message_file 引用的素材
├── bin/<可执行文件>            # 可选：挂进 <data_dir>/bin（已在 PATH）
├── scripts/*.sh               # 可选：init 等一次性脚本（不上 PATH）
└── hooks/<point>/<entry>      # 可选：hook 条目（裸文件或 <名>/run 目录）
```

```toml
[ext]
name = "my-ext"               # 字母开头 [a-z0-9-]，≤32；= 目录名 = cron 命名空间
version = "0.1.0"
description = "一句话说明"
init = "scripts/init.sh"      # 可选：装完/刷新后从已装目录执行，幂等自管

[[cron]]
name = "tick"                 # 条目名 ≤48；cron 全名 = ext:my-ext:tick
schedule = "0 9 * * *"        # 5/6 段，本地时区
message_file = "prompts/tick.txt"   # 与 message 二选一
```

## 四类资源的约定

- **cron**：`[[cron]]` 条目，install 时按名 ensure（缺才建；已存在则
  内容随包更新，`schedule`/`max_runs`/`expires_at` 是部署时机、不覆盖）。
  消息文本优先用 `message_file` 指向包内文件。
- **hooks**：`hooks/<point>/<条目>`。条目名按字典序与用户 hook 混排，
  **扩展约定 `50-` 起**（用户常占 `10-`/`20-`）。
- **bin**：`bin/<文件>` 装完即在 PATH 上（`<data_dir>/bin` 由内核注入
  所有子进程）。文档/ snippet 只写命令名，不写路径。**日常命令才放
  bin**；初始化脚本放 `scripts/`，别放 bin（bin 进所有子进程 PATH）。
- **snippets**：`snippets/*.md` 按文件名序拼进 system prompt（位于项目
  memory 之后、skills 索引之前），无 snippet 的扩展零 prompt 成本。

## 开发回路

```bash
# 1. 在任意目录写包（开发期本地目录，绝对路径最稳）
# 2. 本地安装验证（复制进 extensions/，不是 symlink）
yomi extension install /abs/path/to/my-ext
# 3. 看健康与资源
yomi extension list                 # health: ok/modified/foreign/unreadable/oversized
yomi cron list                      # 找到 ext:my-ext:tick
# 4. 验证效果
yomi cron trigger <job-id>          # 手跑一次 cron
yomi rpc preview_system_prompt      # 看 snippet 是否拼进 SP（grep "Extension:")
# 5. 改了包内容 → 重装才生效（复制语义）
yomi extension install /abs/path/to/my-ext
# 6. 收尾清理
yomi extension remove my-ext
```

GUI 里对应 Config 面板 → Extensions 节：装 / 列 / 卸 / 重装。

## 校验红线（install 时硬拒）

- `name` 非 `[a-z][a-z0-9-]{0,31}`；`[[cron]].name` 非法或重复。
- `message` 与 `message_file` 同时给或都不给。
- manifest 内相对路径越出包根（`../` 逃逸）。
- `schedule` 无未来触发点。
- 包内单文件 > 1 MiB、总量 > 256 MB、文件数 > 1 万（按恶意/损坏拒）。
- `init` 路径字符集须为 `[a-zA-Z0-9._/-]`、目标 ≤1 MB。

## 常见坑

- **改完没生效**：本地源是复制不是 symlink，必须重装；snippet 扫描有
  60s 缓存，等一分钟或新开会话。
- **hook 不触发**：确认有执行位（无执行位 install 会 warn 但不生效）；
  条目名是否符合字典序预期。
- **bin not found**：文件要有执行位；PATH 每次 spawn 子进程时注入，
  已开会话下一条命令即可解析。
- **`mount conflict`**：槽位被用户文件或其他扩展占了；挪走冲突项后
  重跑 install（幂等收敛）。
- **`foreign` 卸载被拒**：目录没有 yomi 安装记录，只能手动删。
- **想改 cron 时刻**：用 `yomi cron update`，重装不会动部署时机。

## 发布与分发

源码进资产仓后按 GitHub 源安装：
`yomi extension install owner/repo[/子目录][@ref]`（`@ref` 可锁分支/
tag/sha）。官方资产仓 `Crescent617/yomi-extensions`，包放 `ext/<名>/`。
