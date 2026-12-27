# memory-system 使用约定

主库 `$YOMI_DATA_DIR/memory`（本机 `~/.yomi/memory`），所有写操作落在主库；主库丢失可重跑 `scripts/memory-init`。`recall` 自动定位，任意目录可用。

## 写入

顶层只放 `NOW.md`、`contacts.md`、`lesson.md`、`archive.md` 与固定目录；新主题文件进 `knowledge/`。

- `NOW.md` 在途工作，一行一条 `任务｜承运 id｜下一步｜详情指针`，≤200 字符；结局先进当天 worklog 再删行。
- `worklog/YYYY-MM-DD.md` 事实流，只追加。每条 `## HH:MM` 首行 ≤120 字符摘要（主体+动作+结论），细节缩进换行、每行 ≤200 字符；命令、清单、表格入代码块，块前一行说明。无事不建文件；更正只在末尾追加，不改正文。
- `diary/YYYY-MM-DD.md` 叙事，第一人称，写给人看，不是 worklog 的复制。
- `lesson.md` 一条一行 ≤200 字符（结论+触发场景）；详解转 `knowledge/` 并留指针。
- `knowledge/` 一主题一文件（>100KB 拆），标题下第一行写 `> 覆盖什么、何时该读。别名：…`；加深原地改，过时事实移 `archive.md`。
- `friend/`、`group/` 活档案，一主体一文件，描述位置同上；只留当前信息，旧事实移 `archive.md`。≥2 次不同互动或明确角色才建 friend 文件，薄联系人留 `contacts.md` 一行。
- `archive.md` 只追加，附来源+归档日期。
- `contacts.md` ID 查表（open_id、app_id、GitLab id）；发私信、@人、解析身份前先查，新 ID 随手记。
- `friend/<name>.todo.txt` 个人待办，`YYYY-MM-DD 任务 due:YYYY-MM-DD`，完成行首加 `x ` 并补日期；这里记本人委托的待办，NOW.md 记在途工作。本人说「记 todo／加一条／销掉／过 todo」时改对应文件，回执必带预期时间（没明示就估一个并说明）。

## 检索与自检

- `recall <词> [词...]`——AND 组合（固定字符串、不区分大小写，同一行须含全部词）；层序 NOW → 稳定知识 → 日期型新→旧 → archive.md，节头 `# 层名 (命中行数)`，路径相对 memory/ 根；0 命中退出码 1。
- `recall -o <词> [词...]`——OR 组合（任一命中即可），想不起准确说法时撒网。
- `recall -e <正则>`——正则检索（单个模式）；语法错误会显示并报 0 命中。
- `recall --audit`——体积与行长预算以它为准，别处不另记；档案目录检查含子目录，超限文件列路径。
- 想不起词用 `ls memory/`。

## 纪律

- 写后回读；被覆盖就以对方为底合并重写。
- 冲突且分不出新旧：两条都留，标 `CONFLICT: A<日期> 说…；B<日期> 说…`。
- 退役：整篇换一行 `MOVED TO <新路径>`，并把别处链接改指它。
- 凭据只写名字，不写值；易变事实（进度、MR 状态）引出处，不抄快照。
- 问人之前先搜记忆。
