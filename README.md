# notebook-logseq

个人 Logseq 图谱。使用 Logseq 打开仓库根目录即可。

## 结构

- `journals/`：按日期记录的收件箱与工作流
- `pages/`：长期主题页；领域层级使用 Logseq namespace
- `logseq/`：图谱配置
- `assets/`：由 Logseq 按需创建和管理的附件目录

磁盘上的 `会计___基础___01 借贷.md` 在 Logseq 中显示为
`会计/基础/01 借贷`。这是页面命名空间，不应改成 `pages/会计/基础/`
这样的普通目录。

入口页为 `[[首页]]`，当前主题索引为 `[[会计/阅读地图]]`。
