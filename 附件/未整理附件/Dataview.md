---
文本标签:
  - Obsidian教程
---

>Dataview 的核心就三样东西：**查什么 + 从哪查 + 怎么筛**。

---

### 一、最常用的 5 种查询类型

| 场景 | 查询类型 | 输出形式 |
|------|----------|----------|
| 列出今天要复习的错题 | `LIST` | 列表 |
| 查看本周所有数学笔记 | `TABLE` | 表格 |
| 统计这个月做了多少题 | `CALENDAR` | 日历视图 |
| 找出所有没写答案的题目 | `TASK` | 任务列表 |
| 展示某个笔记的被链接情况 | `FROM [[某笔记]]` | 反向链接 |

---

### 二、场景 1：错题复习（你最需要的）

```text
LIST
FROM #错题/数学 
WHERE need_review <= date(today)
SORT need_review ASC
```

```dataview
LIST
FROM #错题/数学 
WHERE need_review <= date(today)
SORT need_review ASC
```

**输出**：所有 `need_review` 在今天或之前的数学错题，按复习日期排序。

**需要你的笔记里有**：
- `#错题/数学` 标签（或 `#错题/数学/数列极限` 这种嵌套也行，`FROM #错题/数学` 会包含所有子标签）
- `need_review:: 2026-06-18`（Properties 或正文中都可）

---

### 三、场景 2：本周所有笔记（周复盘）

```text
TABLE file.ctime as "创建时间", tags
FROM ""
WHERE file.cday >= date(today) - dur(7 days)
SORT file.ctime DESC
```

```dataview
TABLE file.ctime as "创建时间", tags
FROM ""
WHERE file.cday >= date(today) - dur(7 days)
SORT file.ctime DESC
```

**输出**：本周创建的所有笔记（不限文件夹），显示创建时间和标签。

**说明**：
- `file.cday` = 创建日期（creation day）
- `dur(7 days)` = 7 天的时间长度
- `date(today) - dur(7 days)` = 7 天前的日期

---

### 四、场景 3：某个 MOC 下的所有笔记

假设你有个 MOC 文件 `OS-内存管理.MOC.md`，里面全是双链：

```markdown
- [[分页存储管理]]
- [[分段存储管理]]
- [[TLB工作原理]]
- [[缺页中断流程]]
```

想列出这个 MOC 引用的所有笔记：

```text
LIST
FROM [[OS-内存管理.MOC]]
```

**更高级**：找出**还没有**被这个 MOC 引用的内存管理笔记（帮你发现“漏网之鱼”）：

```text
LIST
FROM #408/OS/内存管理
WHERE !contains(file.outlinks, [[OS-内存管理.MOC]])
```

---

### 五、场景 4：找出所有带“待复习”标记的笔记

```text
TABLE need_review as "下次复习", file.folder as "位置"
FROM "2-Permanent"
WHERE need_review AND need_review > date(today)
SORT need_review ASC
```

**输出**：所有设置了 `need_review` 且还没到复习日期的笔记。

**注意**：`WHERE need_review` 表示“存在 need_review 这个属性”。如果某个笔记没设这个属性，就不会出现。

---

### 六、场景 5：查看某章的所有错题（如数列极限）

```text
LIST
FROM #错题/数学 
WHERE contains(file.name, "数列极限") OR contains(file.outlinks, "数列极限")
```

**逻辑**：
- 文件名包含“数列极限”的笔记
- 或者**链接到** `[[数列极限]]` 这个笔记的笔记

这样即使你错题笔记标题是 `EP200-T9`，只要内容里有 `[[数列极限]]` 双链，也能被找到。

---

### 七、场景 6：统计本月做了多少道题

```text
CALENDAR file.ctime
FROM "日记" OR #刷题记录
WHERE file.ctime.year = 2026 AND file.ctime.month = 6
```

**输出**：日历视图，哪几天有笔记（或刷题记录）会标出来。

---

### 八、场景 7：收集所有尚未完成的任务

假设你在各个笔记里写了 `- [ ] 复习 TLB` 这样的待办：

```dataview
TASK
FROM ""
WHERE !completed
```

**输出**：所有未完成的任务清单。

**如果你想只看今天日记里的待办**：

```text
TASK
FROM "日记"
WHERE !completed AND file.name = date(today)
```

---

### 九、常用字段速查表

| 字段 | 含义 | 示例 |
|------|------|------|
| `file.name` | 文件名（不含路径） | `EP200-T9` |
| `file.path` | 完整路径 | `2-Permanent/EP200-T9.md` |
| `file.folder` | 所在文件夹 | `2-Permanent` |
| `file.cday` | 创建日期 | `2026-06-11` |
| `file.mday` | 修改日期 | `2026-06-15` |
| `file.ctime` | 创建时间（精确到秒） | `2026-06-11 19:30:00` |
| `file.tags` | 所有标签 | `#错题/数学` |
| `file.outlinks` | 这个笔记链接到的其他笔记 | `[[放缩套路]]` |
| `file.inlinks` | 链接到这个笔记的其他笔记 | 从 `[[EP200-T9]]` 链接过来的 |

---

### 十、一个完整的周复盘查询块（复制即用）

```text
TABLE 
  file.cday as "创建日期",
  need_review as "下次复习",
  tags as "标签"
FROM ""
WHERE file.cday >= date(today) - dur(7 days)
  AND file.folder != "Templates"
SORT file.cday DESC
```

**放到你的 `周复盘-2026-W24.md` 里**，每周自动显示本周所有新笔记。

---

### 十一、避坑建议（针对 Dataview）

| 坑 | 建议 |
|----|------|
| 查询结果为空，怀疑人生 | 先确认笔记里确实有对应的标签或属性。比如 `#错题/数学` 和 `#错题/数学/数列极限` 不是同一个 |
| 日期格式不对 | `need_review:: 2026-06-18` ✅（用 `-` 分隔）<br>`need_review:: 2026/06/18` ❌ |
| 属性写在 Properties 里但查询不到 | Dataview 读 Properties 没问题。检查大小写：`need_review` 和 `need_Review` 不同 |
| 查询太慢 | 限制范围：`FROM "2-Permanent"` 而不是 `FROM ""`，少用 `contains()` |
| 不想写代码 | 那就别用 Dataview。回到你原来的手动摘录，也很好。 |

---

### 十二、核心记忆口诀

```text
FROM 指定范围（标签/文件夹/链接）
WHERE 设置条件（日期/属性/包含）
TABLE 显示表格（列出自选字段）
LIST 显示列表（只列文件名）
SORT 排序（ASC升序/DESC降序）
```

**最常用的组合**：
```text
LIST FROM #错题/数学 WHERE need_review <= date(today)
```

现在你可以复制这个查询，放到你的周复盘文件里，看看能查出什么。如果查不出来，把你的笔记结构截图给我，我帮你调。