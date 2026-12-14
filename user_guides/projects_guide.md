# Projects Guide

This guide explains how to keep the tables and files of one piece of work in a **project**, share the project
with the people you work with, and take your own copy of someone else's project.

## Overview

A project is a place for one piece of work, such as an analysis or a paper. It has:

- **its own tables**, which you write and read with Spark like any other table;
- **its own files**, in a folder for raw data, sample sheets and anything else that is not a table;
- **its own members**, whom you choose one by one.

Use a project when a few people work on the same tables and files. Use your personal catalog (`my`) for work that is
only yours, and a tenant for data that belongs to a whole group. See the
[Tenant SQL Warehouse guide](tenant_sql_warehouse_guide.md) for those two.

Each member has one of three roles:

| Role | Read tables and files | Write tables and files | Add members | Fork | Delete the project |
|------|-------------|--------------|-------------|------|--------------------|
| **author** (who created it) | yes | yes | yes, at either level | yes | yes |
| **read_write** | yes | yes | read-only members only | yes | no |
| **read_only** | yes | no | no | no | no |

A project is **private** when you create it: someone who is not a member cannot see it at all, and to them it
does not exist. You can make it **discoverable**, so that everyone finds its name, description and author with
`browse_projects()`; it still opens nothing to anyone you have not added.

The project functions are **automatically imported** in every notebook. No imports are needed.

## Create a project

```python
project = create_project("soil_microbes", "Soil microbes of the Sierra")

project["project_id"]       # 'soil_microbes_2jcq5j'
project["spark_namespace"]  # 'projects.soil_microbes_2jcq5j'
project["files_path"]       # 's3a://cdm-lake/tenant-general-warehouse/projects/soil_microbes_2jcq5j/'
```

- The first argument is a short name for SQL: it starts with a letter and holds only letters, digits and
  underscores, up to 40 characters. Spaces and hyphens become underscores.
- The second is the project's name for people. It is optional and defaults to the short name.
- The **project ID** is the short name plus six random characters. You use it for every other call.
- You are the project's author. You can have up to 500 projects.

## Write and read tables

A project's tables live in the `projects` catalog, under the project's ID. `spark_namespace` holds the first
two parts of the name:

```python
spark = get_spark_session()
ns = project["spark_namespace"]

df = spark.createDataFrame([(1, "S-001"), (2, "S-002")], ["id", "sample"])
df.writeTo(f"{ns}.samples").createOrReplace()

spark.sql(f"SELECT * FROM {ns}.samples").show()
```

Every member uses the same name, for example `projects.soil_microbes_2jcq5j.samples`.

You do not create the namespace yourself: it exists as soon as the project does.

A project can hold views too. Make them in Spark, inside the project's namespace, and name the project's
tables without it, so that a fork of the project reads its own copies (see [Fork a project](#fork-a-project)):

```python
spark.sql(f"USE {ns}")
spark.sql("CREATE VIEW recent AS SELECT * FROM samples WHERE id > 1")
```

- read_only members read a project's views. The author and read_write members make, replace and drop them.
- A view runs with the access of whoever reads it: it gives nobody data they could not read already.
- A view made in Spark is read by Spark only. Trino and the AI assistants list it but refuse to read it.

## Keep files in a project

Each project has a folder for files that are not tables. `files_path` holds its address:

```python
files = project["files_path"]
# 's3a://cdm-lake/tenant-general-warehouse/projects/soil_microbes_2jcq5j/'

samples = spark.read.csv(f"{files}raw/samples.csv", header=True)
```

- The author and read_write members write files there. read_only members read them.
- In the file browser the folder is `lakehouse_minio/project-<project_id>`, or `project-<project_id>-ro` for a
  read_only member. A new project or a new member shows there within about a minute.
- Spark and pandas take `files_path` as it is. The AWS CLI and `boto3` take the same address with `s3://`
  in place of `s3a://`:

```bash
aws s3 cp samples.csv s3://cdm-lake/tenant-general-warehouse/projects/soil_microbes_2jcq5j/raw/
aws s3 ls s3://cdm-lake/tenant-general-warehouse/projects/soil_microbes_2jcq5j/
```

- List the folder with its final `/`. Without it, the listing is refused.
- Members use their own storage keys, so there is nothing to set up. See the
  [Object Storage (S3) guide](s3_guide.md).

## Use tenant data in a project

A project has no access of its own to a tenant's data. Each member reaches the tenants they belong to, and
joining a project gives nobody access to a tenant. There are three ways to work with tenant data in a project.

**Read it where it is.** If you belong to a tenant, one query can use its tables and the project's:

```python
spark.sql(f"""
    SELECT s.*, g.annotation
    FROM {ns}.samples s JOIN kbase.genomes.annotations g ON s.genome_id = g.id
""").show()
```

This works only for members who belong to that tenant. For the others, the query is refused. A view does not
change that: a view runs with the access of whoever reads it.

**Copy it into the project.** For every member to use it, copy what you need into the project:

```python
spark.table("kbase.genomes.annotations").writeTo(f"{ns}.annotations").create()
```

```bash
aws s3 cp s3://cdm-lake/tenant-general-warehouse/kbase/raw/sites.csv \
    s3://cdm-lake/tenant-general-warehouse/projects/soil_microbes_2jcq5j/raw/
```

- Every member of the project can read the copy, including members who do not belong to the tenant.
  **Copy only data that the tenant allows you to share with the project's members.** BERDL does not check this,
  and it does not record where a copy came from.
- The copy does not follow the tenant: later changes to the tenant's table do not reach it.

**Ask for tenant access.** If every member needs the original, each of them requests access to the tenant. See
[Requesting Tenant Access](requesting-tenant-access.md).

To put a result back into a tenant, a member with write access to that tenant writes it there, the same way.

## See your projects

```python
for p in list_projects():
    print(p["spark_namespace"], p["role"], p["display_name"])
```

`list_projects()` returns the projects you are in, with your role in each. `get_project(project_id)` returns
one of them.

## Find other people's projects

```python
page = browse_projects("soil")
for p in page["projects"]:
    print(p["project_id"], p["author"], p["my_role"], p["display_name"])
```

`browse_projects()` lists every discoverable project and your own, newest first. Each has its `project_id`,
`display_name`, `description`, `author`, `created_at`, `visibility`, `member_count` and `my_role`, your role in it
(`None` if you are not in it).

- `words` keeps the projects whose ID, name, description or author holds them, in any case; `author` keeps one
  person's projects.
- It returns up to 50 projects at a time (`limit`, up to 200). Pass the answer's `next_before` as `before` to get
  the next page; it is `None` on the last.
- Finding a project does not let you into it. To read or write its tables or files, ask its author to add you.

## Let others find a project

```python
set_project_visibility(project["project_id"], "discoverable")
```

- A **discoverable** project shows its ID, name, description, author and member count to every BERDL user in
  `browse_projects()`. Its tables, files, views and members stay closed to everyone you have not added.
- `set_project_visibility(project_id, "private")` takes it out of everyone else's `browse_projects()` again.
- Only the author can change a project's visibility. You can also choose it when you create the project:
  `create_project("soil_microbes", "Soil microbes of the Sierra", visibility="discoverable")`.
- Write a name and description you are happy for everyone to read before you make a project discoverable.

## Share a project

Add someone by their KBase username:

```python
add_project_member(project["project_id"], "alice")                  # read-only
add_project_member(project["project_id"], "bob", access="write")    # read and write
```

- The author adds members at either level and can change a member's level by adding them again.
- A read_write member can add read-only members.
- The person can use the project on their next query. Nothing has to be restarted.
- A person can be a member of up to 500 projects at once, their own included. Adding them to one more is
  refused with `… already holds 500 namespace grants, the most a user may hold`: they leave a project they no
  longer need, and then you add them again. Someone in several hundred projects will find reading and writing
  data a little slower, in every project they are in.

List and remove members:

```python
list_project_members(project["project_id"])
remove_project_member(project["project_id"], "alice")
```

The author can remove anyone else. Any other member can remove themself to leave the project.

Each member in the list says who added them (`added_by`) and how they joined (`joined_via`): `created` or `forked`
for the author, `added` by the author, `shared` by a read_write member.

The author can also read the project's membership history, newest first: who was added, changed or removed, by
whom and when.

```python
history = get_project_history(project["project_id"])
for e in history["events"]:
    print(e["at"], e["event"], e["username"], "by", e["actor"])
```

`event` is `grant_created` when someone is added, `access_level_changed` when their level changes and
`grant_revoked` when they are removed or leave; `sync_healed` marks the moment their access took effect. A project
with a long history comes in pages: pass the answer's `next_before` as `before` to get the older events.

**A read_write member can change and drop the project's tables.** BERDL keeps no copy of a dropped table, so
give write access only to people who need it.

## Fork a project

A fork is a new project of your own that starts with a copy of another project's files, tables and views.
Use it to try something without touching the original.

```python
mine = fork_project("soil_microbes_2jcq5j", "soil_mine")

mine["fork"]["status"]      # 'complete'
spark.sql(f"SELECT count(*) FROM {mine['spark_namespace']}.samples").show()
```

- You can fork a project if you are its author or a read_write member.
- You become the new project's author. The original's members are **not** copied.
- Your fork is private, even when the original is discoverable. Pass `visibility="discoverable"` to make it
  discoverable.
- The files come first: every file in the original's files folder is copied to the same name in your fork's,
  each as it is when the copy reaches it. A file deleted from the original meanwhile is skipped.
- Each table is copied as it stood when you asked, without its history. Later changes to the original do
  not reach your fork, and your changes do not reach the original.
- The views come last. A view that names the original's tables without the namespace reads your fork's
  copies. A view whose SQL names the original project in full is copied as it is: it still reads the
  original's tables, and `fork["views"]` marks it with `names_parent`. Make it again in your fork if you
  want it to read your copies.
- A project with more than 20 GiB of tables and files together cannot be forked for now.
- A fork whose own copy has not finished cannot be forked yet: wait until `get_fork` says `complete`.
- To run a stopped copy again (`retry_fork`) you must still be the original's author or a read_write member.

By default `fork_project` waits until the copy ends. Always check `fork["status"]`: the new project exists
even when the copy did not finish. If waiting fails (the service did not answer), the error names the new
project, so you can follow its copy with `get_fork`.

| Status | Meaning | What to do |
|--------|---------|------------|
| `complete` | The files, every table and every view were copied | Nothing |
| `failed` or `interrupted` | The copy stopped part-way | `retry_fork(project_id)`: it goes on after the last file and from the tables and views already copied |
| `pending` or `copying` | Still running | `get_fork(project_id)` to look again |

For a large project, start the copy without waiting and check on it later:

```python
mine = fork_project("soil_microbes_2jcq5j", "soil_mine", wait=False)
get_fork(mine["project_id"])["status"]
```

## Delete a project

Only the author can delete a project, and only when it holds no tables, no views and no files. Deleting a
project never deletes your work, so drop its tables and views and delete its files first:

```python
ns = project["spark_namespace"]
for row in spark.sql(f"SHOW VIEWS IN {ns}").collect():
    spark.sql(f"DROP VIEW {ns}.{row.viewName}")
for row in spark.sql(f"SHOW TABLES IN {ns}").collect():
    spark.sql(f"DROP TABLE {ns}.{row.tableName} PURGE")
```

```bash
aws s3 rm --recursive s3://cdm-lake/tenant-general-warehouse/projects/soil_microbes_2jcq5j/
```

```python
delete_project(project["project_id"])
```

## Query a project from Trino and from AI assistants

- **Trino** shows a project as a schema of the `projects` catalog, for example
  `projects.soil_microbes_2jcq5j.samples`. Trino is read-only. See the [Trino guide](trino_guide.md).
- **AI assistants** (Claude Code and others that use the BERDL MCP server) list your projects as
  `projects.<project_id>` beside your other databases. See the
  [Claude Code guide](claude_code_guide.md).

Trino can take up to five minutes to follow a change: a new project or a new member may not show at once,
and a removed member can still read through Trino for up to five minutes. Spark follows a change on the
next query.

## Troubleshooting

| What you see | Why | What to do |
|--------------|-----|------------|
| `Project '…' not found` | The ID is wrong, or you are not a member | Check `list_projects()`; ask the author to add you |
| `Project '…' not found` for a project you found with `browse_projects()` | Finding a project does not make you a member | Ask its author to add you |
| `Only the project's author can change the project's visibility` | You are a member, not the author | Ask the author |
| `'…' is not a project in your directory. Start again from the first page.` | The `before` you passed is not a project `browse_projects()` showed you, or it was made private or deleted since | Call `browse_projects()` again without `before` |
| `create_project` is not defined, or the catalog `projects` is not found | Your notebook server started before projects were available | Restart your server: stop it from the hub's control panel and start it again |
| Writing a table or a file fails with `AccessDenied` or `Forbidden` | You are a read_only member | Ask the author for write access |
| `A read-only collaborator cannot fork a project` | Only the author and read_write members can fork | Ask the author for write access |
| `… a fork can copy at most 20.0 GiB of both together for now` | The project's tables and files are over the fork's size limit | Copy the tables and files you need into a project of your own |
| A view in your fork reads the original's tables (`names_parent` in `fork["views"]`) | Its SQL names the original project in full | Make the view again in your fork, naming the tables without the namespace |
| `… already holds 500 namespace grants, the most a user may hold` | The person is in as many projects as BERDL allows | They leave a project they no longer need; then add them again |
| `You already have 500 projects, the most …` | You are the author of as many projects as BERDL allows | Delete a project you no longer need |
| `… is a fork whose own copy is …, so it does not hold all its tables yet` | The project you fork is itself a fork still being copied | Fork it once `get_fork` on it says `complete` |
| A query that reads a tenant's table works for you but not for another member | They do not belong to that tenant | Copy the data into the project, or they request access to the tenant |
| `delete_project` is refused | The project still holds tables | Drop the tables first |
| `Project '…' still holds 1 view(s)` | The project still holds views | Drop the views first (`SHOW VIEWS IN …`) |
| `Project '…' still holds files in …` | The project's files folder is not empty | Delete the files first (`aws s3 rm --recursive …`) |
| `aws s3 ls` of a project's files folder says `AccessDenied` | The address has no final `/` | Add the final `/` |
| The file browser has no `project-…` folder | You joined less than a minute ago, or your notebook server started before projects had files folders | Wait a minute; if it is still missing, restart your server |
| Trino says `Cannot access catalog projects`, or `cannot select from schema '…' in catalog 'projects'` | You are not a member of that project, or Trino has not followed a recent change yet | Check `list_projects()`; after a change, wait five minutes and try again |

## Function reference

| Function | What it does |
|----------|--------------|
| `create_project(slug, display_name=None, description="", visibility="private")` | Create a project; you are its author |
| `list_projects()` | The projects you are in, with your role |
| `browse_projects(words=None, author=None, limit=50, before=None)` | Every discoverable project and your own, newest first |
| `set_project_visibility(project_id, visibility)` | Make a project `"private"` or `"discoverable"` (author only) |
| `get_project(project_id)` | One project you are in, with its `spark_namespace` and `files_path` |
| `delete_project(project_id)` | Delete a project with no tables, views or files (author only) |
| `list_project_members(project_id)` | The project's members, the author first |
| `add_project_member(project_id, username, access="read")` | Add a member, or change their level; `access` is `"read"` or `"write"` |
| `remove_project_member(project_id, username)` | Remove a member, or leave the project yourself |
| `get_project_history(project_id, limit=100, before=None)` | Who was added, changed or removed, by whom and when (author only) |
| `fork_project(project_id, slug, display_name=None, description="", wait=True, timeout=1800, visibility="private")` | Make your own project with a copy of this one's files, tables and views |
| `get_fork(project_id)` | How the copy into a fork is going |
| `retry_fork(project_id, wait=True, timeout=1800)` | Run a fork's copy again after it failed or was interrupted |
