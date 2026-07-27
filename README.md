# 日语题库

这是一个纯静态网页题库，可部署到 GitHub Pages。题目、收藏、笔记、错题、分类和练习记录默认保存在浏览器本地，也可通过 Supabase 做轻量同步。

## 已有功能

- 进入前确认用户名和密码
- 首页选择 `N5`、`N4`、`N3`、`N2`、`N1`
- 选择级别后进入练习册页，可选真题、红宝书、蓝宝书、红蓝宝书、专项练习
- 练习册支持分类管理
- 真题按年份整套或题型专项练习
- 其他练习册按通用分组练习，分组可以是章节、单元、套题、来源等
- 题目页单选作答、题号跳转、加入收藏、记录笔记
- 错题会在提交练习后自动进入错题集
- 收藏、笔记、错题集支持分类筛选、批量调整分类
- 笔记支持加粗、下划线、删除线、字号、高光、字体颜色、清除格式
- 收藏、笔记、错题集支持按分类和题目导出 PDF
- 管理员账户可使用手动备份/恢复
- Supabase 轻量同步：按用户名和密码上传/下载同一份数据

## GitHub Pages 部署

见 [GITHUB_PAGES_DEPLOY.md](./GITHUB_PAGES_DEPLOY.md)。

最少需要上传：

- `index.html`
- `.nojekyll`
- `README.md`

如果希望线上页面内置同步配置，把 `sync-config.example.js` 复制为 `sync-config.js`，填入 Supabase URL 和 anon key 后一起上传。

## Supabase 表

在 Supabase SQL Editor 中执行：

```sql
create table if not exists public.question_bank_sync (
  username text primary key,
  password_hash text not null,
  password_salt text not null,
  data jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.question_bank_sync enable row level security;

drop policy if exists "allow anon read sync data" on public.question_bank_sync;
drop policy if exists "allow anon insert sync data" on public.question_bank_sync;
drop policy if exists "allow anon update sync data" on public.question_bank_sync;
drop policy if exists "allow anon delete sync data" on public.question_bank_sync;

create policy "allow anon read sync data"
on public.question_bank_sync
for select
to anon
using (true);

create policy "allow anon insert sync data"
on public.question_bank_sync
for insert
to anon
with check (true);

create policy "allow anon update sync data"
on public.question_bank_sync
for update
to anon
using (true)
with check (true);

create policy "allow anon delete sync data"
on public.question_bank_sync
for delete
to anon
using (true);
```

说明：

- 第一次上传某个用户名时，会创建该用户名的密码记录。
- 后续上传或下载同一用户名的数据时，会校验密码。
- 登录后如果已配置 Supabase，会自动尝试下载云端数据。
- 本地数据变更后，会延迟自动上传。
- 这是轻量同步，不消耗 token，但 anon key 会暴露在前端。个人使用可以接受，正式账号系统需要后端。

## 题目 JSON 格式

```json
[
  {
    "id": "n4-2021-07-moji-001",
    "level": "N4",
    "book": "真题",
    "year": "2021-07",
    "group": "2021-07",
    "category": "文字",
    "section": "問題1",
    "number": 1,
    "prompt": "题干文本",
    "choices": ["选项1", "选项2", "选项3", "选项4"],
    "answerIndex": 0,
    "explanation": "解析文本",
    "source": "2021年7月N4真题.pdf",
    "origin": "official"
  }
]
```

`book` 可以是 `真题`、`红宝书`、`蓝宝书`、`红蓝宝书` 或自定义练习册名称。

`group` 是通用分组字段。真题可以写年份；教材类练习册可以写章节、单元、模块或练习编号。

导入时只有 `prompt` 和 `choices` 是必须的。`level`、`book`、`group` 会按当前页面选择自动补齐；`year`、`category`、`section`、`answerIndex`、`explanation` 可以留空。没有 `answerIndex` 的题会显示为“暂无标准答案”，不参与判分，也不会自动进入错题集。答案字段兼容 `answerIndex`、`answerindex`、`answer_index`；也可以写 `answer: 1` 表示第 1 个选项。

`category` 建议使用：`文字`、`語彙`、`文法`、`読解`、`聴解`。留空时不会出现在题型专项筛选里，但仍可按整组练习。

## PDF 导出

PDF 依赖浏览器打印。页面已设置为尽量保留高亮和字体颜色；如果 PDF 中仍看不到高亮，请在浏览器打印设置里开启“背景图形”或“打印背景颜色”。
