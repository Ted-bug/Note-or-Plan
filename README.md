# Note-or-Plan
笔记本备忘录
1. 使用者请修改掉我的相关信息
2. 注意数据库相关字段的创建：时间太久了，找到sqlite执行插入更新的代码位置猜一下字段吧（字段真的不多）

## 数据库结构（SQLite）

数据库：`note.db`，定义位于 `DBHelper.java`，表名 `information`：

```sql
CREATE TABLE information (
    i       INTEGER PRIMARY KEY AUTOINCREMENT,
    title   VARCHAR(256),
    content VARCHAR(256)
);
```

- 插入：`AddFragment.java` 只写 `title`、`content`，`i` 由自增主键自动生成
- 查询：`MainFragment.java` 取 `title` 做列表；`MainFragmentAdapter.java` 取 `title` + `content`
- 更新：`MessageActivity.java` `UPDATE information SET title=?, content=? WHERE title=?`
- 删除：同在 `MessageActivity.java`，以 `title` 为条件

## 作者信息

制作者：XX软工X班XXX；学号：1814XXXXXXX627（见 `AboutFragment.java`）
