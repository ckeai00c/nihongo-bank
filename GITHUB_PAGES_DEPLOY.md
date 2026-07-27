# GitHub Pages 部署说明

## 1. 建仓库

把本文件夹中的文件上传到一个 GitHub 仓库根目录，至少需要：

- `index.html`
- `.nojekyll`
- `README.md`

如果希望用户不用每台设备手动填写 Supabase 配置，把 `sync-config.example.js` 复制为 `sync-config.js`，并填入你的 Supabase URL 和 anon key。

## 2. 开启 Pages

在 GitHub 仓库中进入：

`Settings` -> `Pages` -> `Build and deployment`

选择：

- Source: `Deploy from a branch`
- Branch: `main`
- Folder: `/ (root)`

保存后等待 GitHub 生成网址。

## 3. 好记网址

GitHub Pages 默认网址通常是：

`https://你的用户名.github.io/仓库名/`

如果仓库名叫 `nihongo-bank`，网址会相对好记。也可以在 Pages 设置里绑定自定义域名。

## 4. Supabase 表

在 Supabase SQL Editor 里执行：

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

当前轻量同步是静态网页前端方案，按网页入口里的用户名保存一份云端数据。它不消耗 token，但 anon key 会暴露在前端。建议仅用于个人题库；更正式的账号系统需要后端服务和更严格的权限规则。
