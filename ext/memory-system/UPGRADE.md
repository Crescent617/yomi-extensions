# memory-system 迁移指南

## 1.1.1 → 1.2.0（2026-12-27）

`recall` 检索语法重排，面向 Agent 使用：

- `recall <词> [词...]`：AND 组合（固定字符串、不区分大小写，同一行须含全部
  词）。原先只搜第一个词、其余静默丢弃。
- `recall -o <词> [词...]`：OR 组合，任一命中即可。
- `recall -e <正则>`：显式正则（单个模式）。关键词默认改按固定字符串匹配
  （`-F`），`func(` 这类带元字符的词不再静默失败；`-e` 语法错误会显示。
- 退出码：0 命中 / 1 无命中 / 2 用法错（原先恒为 0）。
- 输出按层分节：节头 `# 层名 (命中行数)`，路径相对 memory/ 根（原先是绝对
  路径，每行多吃约 28 字符预算）。
- 稳定知识层的截断改为按文件轮转：每个文件先出第 1 条再出第 2 条，不再被
  路径字母序靠前的文件占满配额。日期型层仍按日期新→旧。
- `--audit` 的档案目录检查改为递归子目录（原先只扫 `knowledge/*.md`，漏掉
  `knowledge/lessons/` 等），超限文件列出相对路径。

## 1.1.0 → 1.1.1（2026-12-03）

- `recall --audit` 的行长改按**字符**计（原先 `awk length` 在 C locale 下数
  字节，200 字节≈66 汉字，中文条目几乎全部误报）。`NOW`、`worklog` 首行、
  细节行、`lesson` 条长的判定都受影响。
- `lesson.md` 单条上限 120 → 200 字符：中文一条要装结论、触发场景与判据，
  120 压不下，实际执行不了。
- janitor 报告上限 4 → 8 KB（改动多的班次 4 KB 装不下改动全单）。

## 1.0.3 → 1.1.0（2026-12-03）

`recall` 加了体检模式，snippet 与 janitor 改成"体检驱动"。行为变化：

- `recall <词>` 结果内容不变，顺序改为按路径稳定排序（跨目录的先后会
  和旧版不同，可复现）。
- 新增 `recall --audit`：报告各层体积、超长行、缺描述的文件，末行
  `AUDIT: n 项超限`（全合规时退出码 0，否则 1）。预算数字只活在脚本里。
- snippet 新增写入形状（worklog 首行 ≤120 字符摘要、细节行 ≤200、命令
  入代码块）、标题下第一行 `> 覆盖什么、何时读。别名：…` 约定、并发三条（写后回读、
  `CONFLICT:` 双记、`MOVED TO` 存根）。
- janitor 改为先跑 `recall --audit` 再按超限项修，新增抽查核对
  （`verified:` / `stale:`）与报告 ≤4KB。
- dream 只加一句：写进 lesson 的教训 ≤120 字符。

升级命令（复制语义，必须重装才生效）：

```bash
yomi extension install <包路径>
```

装完第一次 janitor 会显示两类历史欠账（`NOW.md` 与 `lesson.md` 体积
超限、`knowledge/` 等缺描述）。它按"先落盘后删"和"分天处理"的
顺序迁移，不会一次清空；`NOW.md` 的在办条目保留。想提前收敛可手动跑
一次 `recall --audit` 看清单。

回退：`cp -a ~/.yomi/backup/memory-system-<时间戳> ~/.yomi/extensions/memory-system`
后重装。

# 旧形态迁移：从 memory-system-setup skill 到扩展包

写给还在用旧 skill 形态记忆系统的用户（装过 `memory-system-setup`
skill，从没跑过 `yomi extension install`）的维护 agent。按顺序执行，
每步有验证点，异常停在该步排查。

## 旧形态判定（满足即适用）

- `yomi extension list` 里没有 memory-system
- 记忆数据在 **workspace 下的 `memory/`**（如 `~/.yomi/workspace/memory/`，
  由 skill 按 workspace 引导），不在 `~/.yomi/memory/`
- `yomi cron list` 里有裸名 `dream` / `janitor` 两条 job
- workspace `AGENTS.md` 有一段 `## Memory` 纪律文字

新旧核心差异：**旧形态数据跟着 workspace 走，新形态锚定
`$YOMI_DATA_DIR/memory`（即 `~/.yomi/memory/`）**——所以迁移有两件
必做的事：搬数据、清老 cron。

## 迁移步骤

```bash
# 1. 升级 yomi（CLI 与 GUI 都要，扩展系统需要 ≥ 0.11.0）
brew upgrade yomi && brew upgrade --cask yomi-app
yomi --version        # 验证：≥ 0.11.0

# 2. 迁移记忆数据：workspace/memory → ~/.yomi/memory（扩展的锚定点）
ls ~/.yomi/memory 2>/dev/null && { echo "目标已存在，先人工合并"; exit 1; }
mv ~/.yomi/workspace/memory ~/.yomi/memory

# 3. 删掉旧 recall 脚本（检索改由扩展的 recall 命令提供）
rm -f ~/.yomi/memory/recall

# 4. 装扩展（init 钩子幂等：缺的种子文件才建，刚迁的数据一个不碰）
yomi extension install Crescent617/yomi-extensions/ext/memory-system
```

第 2 步若目标已存在（部分迁移过）：用 `rsync -a ~/.yomi/workspace/memory/ ~/.yomi/memory/`
合并，逐文件核对冲突（NOW.md、当天 worklog 重点看），确认无误后删除
workspace 下的旧目录。

第 4 步若报 `mount conflict: ... bin/recall ...`：老的 recall 被手动
放进了 `~/.yomi/bin/` 占槽位，挪走后重跑 install。

## 清理老 cron（不做会双跑）

扩展装好后会产生 `ext:memory-system:dream` 和 `ext:memory-system:janitor`。
旧裸名的两条还在的话，每天 janitor/dream 各跑两遍：

```bash
yomi cron list                 # 找裸名 dream / janitor（非 ext: 前缀）
yomi cron delete <旧 job id>   # 两条都删
```

## 清理旧痕迹

1. workspace `AGENTS.md` 的 `## Memory` 段：整段删除（扩展的
   snippet 已把纪律拼进每个会话的系统提示词，留着重复占位）。其他
   内容不动。
2. `rm -rf ~/.agents/skills/memory-system-setup`：skill 已被扩展取代，
   留着会让 agent 读到过时指引。

## 验证（全部通过才算完）

```bash
yomi extension list
# 期望：memory-system  1.0.1  ok  …  2 cron, 0 hooks, 1 bins, 1 snippets
```

- install 输出有 `init scripts/memory-init ran: memory system ready at ...`
- `ls ~/.yomi/workspace/memory` 不存在（旧目录已迁走）；`~/.yomi/memory/` 下旧文件原样在（抽查最近一期 worklog）
- `recall <一个只存在于旧数据的词>` 能命中——证明数据迁移后检索链路通
- `yomi cron list | grep -E 'dream|janitor'`：只剩 `ext:memory-system:` 前缀的两条，裸名零残留
- `yomi rpc preview_system_prompt | grep "Extension: memory-system"` 有输出
- workspace AGENTS.md 不再有 `## Memory` 段

## 已是扩展 1.0.0 的用户（yomi 0.10.55/56 期间装的）

`yomi extension remove memory-system` → 若提示目录 foreign 拒删，
`rm -rf ~/.yomi/extensions/memory-system` → 重新 install。原因：那两版
的安装记录是老格式（包内 ext.lock），新版注册表不再收养。

## 常见问题

| 现象 | 处置 |
|---|---|
| 第 2 步目标已存在 | 按 rsync 合并路径走，重点核对 NOW.md 与当天 worklog |
| install 报槽位 occupied / mount conflict | 老脚本占了 `~/.yomi/bin` 槽位，挪走后重跑 |
| 迁移后 recall 搜不到旧记忆 | 第 2 步没迁对位置；确认数据在 `~/.yomi/memory/` 且第 3 步删的是脚本不是数据 |
| 新旧 cron 同时出现在 list | 清理老 cron 那步没做完 |
| 想回退 | `yomi extension remove memory-system`；记忆数据在 `~/.yomi/memory/`，纯 markdown 无格式锁，回退零成本 |
