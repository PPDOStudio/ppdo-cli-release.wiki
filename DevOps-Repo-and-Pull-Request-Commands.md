# Azure DevOps: repos and pull requests

Projects, Git repositories, branch policies and pull requests, plus user look-ups and `ado api`, which sends any Azure DevOps REST request.

Every command also takes the [global options](Command-Reference#global-options). The **class** says what a command may do: see [Command reference](Command-Reference#command-classes).

| Command | Class | What it does |
|---|---|---|
| [`ado api`](#ado-api) | M | Any REST request (auth, retries, paging and errors handled) |
| [`ado project list`](#ado-project-list) | R | Projects in the organization |
| [`ado repo branches`](#ado-repo-branches) | R | Branches with their latest commit, newest first |
| [`ado repo commits`](#ado-repo-commits) | R | Commit history, newest first |
| [`ado repo diff`](#ado-repo-diff) | R | Changes between two branches, tags or commits (unified diff, or `--stat`) |
| [`ado repo file`](#ado-repo-file) | R | A file's content at a branch, tag or commit |
| [`ado repo get`](#ado-repo-get) | R | One repository |
| [`ado repo list`](#ado-repo-list) | R | Repositories in the project |
| [`ado repo policies`](#ado-repo-policies) | R | Branch policies and repository restrictions |
| [`ado repo tree`](#ado-repo-tree) | R | Files and folders under a path, at a branch, tag or commit |
| [`ado pr auto-complete`](#ado-pr-auto-complete) | W | Turn auto-complete on (or `--off`) as the signed-in user |
| [`ado pr checks`](#ado-pr-checks) | R | How each branch policy stands on a pull request |
| [`ado pr comment`](#ado-pr-comment) | W | Add a comment, or reply to a thread |
| [`ado pr complete`](#ado-pr-complete) | W | Complete (merge) a pull request now |
| [`ado pr create`](#ado-pr-create) | W | Create a pull request |
| [`ado pr diff`](#ado-pr-diff) | R | Changes in a pull request (unified diff, or `--stat`) |
| [`ado pr get`](#ado-pr-get) | R | Pull request details, reviewers and status |
| [`ado pr link`](#ado-pr-link) | W | Link work items to a pull request |
| [`ado pr list`](#ado-pr-list) | R | Pull requests in the project (newest first) |
| [`ado pr resolve`](#ado-pr-resolve) | W | Set a comment thread's status (default: fixed, shown as Resolved) |
| [`ado pr threads`](#ado-pr-threads) | R | Comment threads |
| [`ado pr update`](#ado-pr-update) | W | Edit a pull request's title or description, or draft/publish it |
| [`ado user get`](#ado-user-get) | R | A user by email, UPN or full display name |

## ado api

Any REST request (auth, retries, paging and errors handled).

**Class:** M (Depends on the method)

```text
ppdo-cli ado api [options] <method> <path>
```

| Argument | Description |
|---|---|
| `method` | GET \| POST \| PATCH \| PUT \| DELETE |
| `path` |  |

| Option | Description |
|---|---|
| `--body <@file\|-\|json>` | Request body: `@file`, - for stdin, or inline JSON |
| `--header <k:v>` | Extra header (repeatable) |
| `--param <k=v>` | Query parameter (repeatable) |
| `--api-version <v>` | Default 7.1 |
| `--host <host>` | DevOps host (default: core = dev.azure.com) (choices: "core", "vssps", "vsrm", "analytics", "feeds", "pkgs", "vsaex", default: "core") |
| `--paginate` | Follow continuation tokens; items are the output |
| `--limit <n>` | Stop after n items (with `--paginate`) |
| `--save <file>` | Write the response body to a file |

## ado project

### ado project list

Projects in the organization.

**Class:** R (Read)

```text
ppdo-cli ado project list [options]
```

| Option | Description |
|---|---|
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

## ado repo

### ado repo branches

Branches with their latest commit, newest first.

**Class:** R (Read)

```text
ppdo-cli ado repo branches [options] <repo>
```

branches with their latest commit, newest first

Each has its name, commit, author, updated (when its latest commit was made) and message, and ahead and behind: the commits it has that the base branch doesn't, and the reverse. The base is the default branch (marked default) unless `--base` names another.

| Argument | Description |
|---|---|
| `repo` | Repository name or id |

| Option | Description |
|---|---|
| `--name <pattern>` | Only these branches: `*` is a wildcard, a,b for several |
| `--base <branch>` | Count ahead/behind against this branch |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado repo commits

Commit history, newest first.

**Class:** R (Read)

```text
ppdo-cli ado repo commits [options] <repo> [path]
```

commit history of a branch, tag or commit, newest first

`<path>` keeps the commits that changed that file or folder (renames aren't followed). `--not-in` keeps the commits that aren't in another ref, like git log `<not-in>`..`<ref>`. `--since` and `--until` go by commit date.

`<ref>` is a branch (default: the repo's default branch), a tag as refs/tags/`<name>`, or a full 40-character commit SHA. Paths start at the repo root, with or without a leading /.

| Argument | Description |
|---|---|
| `repo` | Repository name or id |
| `path` | Only commits that changed this file or folder |

| Option | Description |
|---|---|
| `--ref <ref>` |  |
| `--not-in <ref>` | Only commits that aren't in this ref |
| `--author <text>` | Author name or email contains this (ignoring case) |
| `--since <when>` | Committed after: 30m, 12h, 7d, 2w or a date |
| `--until <when>` | Committed before: 30m, 12h, 7d, 2w or a date |
| `--work-items` | Add the work items linked to each commit |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado repo diff

Changes between two branches, tags or commits (unified diff, or `--stat`).

**Class:** R (Read)

```text
ppdo-cli ado repo diff [options] <repo> <base> <target>
```

changes between two branches, tags or commits (unified diff, or `--stat`)

Like a pull request, it shows what `<target>` changed since it split from `<base>` (git diff base...target); `--no-merge-base` compares the two as they are. JSON output also has ahead and behind (commits `<target>` has that `<base>` doesn't, and the reverse) and `merge_base.`

`<ref>` is a branch (default: the repo's default branch), a tag as refs/tags/`<name>`, or a full 40-character commit SHA. Paths start at the repo root, with or without a leading /.

| Argument | Description |
|---|---|
| `repo` | Repository name or id |
| `base` | Ref to compare from, e.g. main |
| `target` | Ref to compare, e.g. feature/x |

| Option | Description |
|---|---|
| `--file <path>` | Only this file |
| `--stat` | List changed files only |
| `-U, --unified <n>` | Context lines (default 3) |
| `--no-merge-base` | Compare `<base>` and `<target>` directly |

### ado repo file

A file's content at a branch, tag or commit.

**Class:** R (Read)

```text
ppdo-cli ado repo file [options] <repo> <path>
```

a file's content at a branch, tag or commit

JSON output carries the content as text; `-o` table or tsv prints it raw. A binary file needs `--save`.

`<ref>` is a branch (default: the repo's default branch), a tag as refs/tags/`<name>`, or a full 40-character commit SHA. Paths start at the repo root, with or without a leading /.

| Argument | Description |
|---|---|
| `repo` | Repository name or id |
| `path` |  |

| Option | Description |
|---|---|
| `--ref <ref>` |  |
| `--save <file>` | Write the file here instead of printing it |

### ado repo get

One repository.

**Class:** R (Read)

```text
ppdo-cli ado repo get [options] <name>
```

| Argument | Description |
|---|---|
| `name` | Repository name or id |

### ado repo list

Repositories in the project.

**Class:** R (Read)

```text
ppdo-cli ado repo list [options]
```

| Option | Description |
|---|---|
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado repo policies

Branch policies and repository restrictions.

**Class:** R (Read)

```text
ppdo-cli ado repo policies [options] <repo>
```

branch policies and repository restrictions

Each has its id, type, required (blocking) or optional, enabled, branches (main, release/`*`, or (default branch)) or none for a push restriction on the whole repository, `all_repos` for a project-wide policy, and settings. `--branch` lists only the policies that apply to that branch, including project-wide ones.

| Argument | Description |
|---|---|
| `repo` | Repository name or id |

| Option | Description |
|---|---|
| `--branch <branch>` | Only the policies that apply to this branch |

### ado repo tree

Files and folders under a path, at a branch, tag or commit.

**Class:** R (Read)

```text
ppdo-cli ado repo tree [options] <repo> [path]
```

files and folders under a path, at a branch, tag or commit

`<ref>` is a branch (default: the repo's default branch), a tag as refs/tags/`<name>`, or a full 40-character commit SHA. Paths start at the repo root, with or without a leading /.

| Argument | Description |
|---|---|
| `repo` | Repository name or id |
| `path` | Folder (default: the root) (default: "/") |

| Option | Description |
|---|---|
| `--ref <ref>` |  |
| `--one-level` | Only the folder's direct children |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

## ado pr

### ado pr auto-complete

Turn auto-complete on (or `--off`) as the signed-in user.

**Class:** W (Write)

```text
ppdo-cli ado pr auto-complete [options] <pr>
```

turn auto-complete on (or `--off`) as the signed-in user

Options the PR already has are kept unless given. Policies must pass first; there is no bypass. `--ignore-policy` names optional policies (configuration ids) not to wait for.

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--off` | Turn auto-complete off |
| `--merge-strategy <strategy>` | Merge is a no-fast-forward merge (choices: "merge", "squash", "rebase", "rebase-merge") |
| `--delete-source-branch` |  |
| `--transition-work-items` | Move linked work items to their next state |
| `--message <text\|@file>` | Merge commit message |
| `--conflict-authorship-commits` | Merge option: author conflict resolutions as their own commits |
| `--no-renames` | Merge option: don't detect renames |
| `--ignore-policy <id>[,<id>...]` | Optional policy configuration ids not to wait for |

### ado pr checks

How each branch policy stands on a pull request.

**Class:** R (Read)

```text
ppdo-cli ado pr checks [options] <pr>
```

how each branch policy stands on a pull request

Each has its policy id (what pr auto-complete `--ignore-policy` takes for an optional one), type, required, status (approved, queued, running, rejected or broken) and blocks: true when it stops the PR from completing now. A build policy adds its run.

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--not-applicable` | Include policies that don't apply to this PR |

### ado pr comment

Add a comment, or reply to a thread.

**Class:** W (Write)

```text
ppdo-cli ado pr comment [options] <pr>
```

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--body <text\|@file\|->` |  |
| `--thread <id>` | Reply to this thread |
| `--file <path>` | Comment on a file (new thread) |
| `--line <n>` | Line in `--file` |
| `--end-line <n>` | With `--line`: last line of the range |
| `--status <status>` | Status of the new thread (default active) (choices: "active", "pending", "fixed", "wont-fix", "closed", "by-design") |

### ado pr complete

Complete (merge) a pull request now.

**Class:** W (Write)

```text
ppdo-cli ado pr complete [options] <pr>
```

complete (merge) a pull request now

Never bypasses branch policies: if a required policy isn't passing, it stops with exit 8. Options the PR already has are kept unless given.

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--merge-strategy <strategy>` | Merge is a no-fast-forward merge (choices: "merge", "squash", "rebase", "rebase-merge") |
| `--delete-source-branch` |  |
| `--transition-work-items` | Move linked work items to their next state |
| `--message <text\|@file>` | Merge commit message |
| `--conflict-authorship-commits` | Merge option: author conflict resolutions as their own commits |
| `--no-renames` | Merge option: don't detect renames |

### ado pr create

Create a pull request.

**Class:** W (Write)

```text
ppdo-cli ado pr create [options]
```

| Option | Description |
|---|---|
| `--repo <name>` |  |
| `--source <branch>` |  |
| `--target <branch>` |  |
| `--title <title>` |  |
| `--description <@file.md\|text>` | Markdown body (max 4000 characters) |
| `--draft` |  |
| `--work-item <id\|url>[,...]` | Link work items (repeatable) |

### ado pr diff

Changes in a pull request (unified diff, or `--stat`).

**Class:** R (Read)

```text
ppdo-cli ado pr diff [options] <pr>
```

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--file <path>` | Only this file |
| `--stat` | List changed files only |
| `-U, --unified <n>` | Context lines (default 3) |

### ado pr get

Pull request details, reviewers and status.

**Class:** R (Read)

```text
ppdo-cli ado pr get [options] <pr>
```

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

### ado pr link

Link work items to a pull request.

**Class:** W (Write)

```text
ppdo-cli ado pr link [options] <pr>
```

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--work-item <id\|url>[,...]` |  |

### ado pr list

Pull requests in the project (newest first).

**Class:** R (Read)

```text
ppdo-cli ado pr list [options]
```

| Option | Description |
|---|---|
| `--repo <name>` |  |
| `--status <status>` | (choices: "active", "completed", "abandoned", "all", default: "active") |
| `--creator <me\|upn>` |  |
| `--reviewer <me\|upn>` |  |
| `--source <branch>` | Only PRs from this branch |
| `--target <branch>` | Only PRs into this branch |
| `--limit <n>` | Return at most n items (default 100) |
| `--all` | No cap |

### ado pr resolve

Set a comment thread's status (default: fixed, shown as Resolved).

**Class:** W (Write)

```text
ppdo-cli ado pr resolve [options] <pr> <thread>
```

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |
| `thread` | Thread id (from pr threads) |

| Option | Description |
|---|---|
| `--status <status>` | (choices: "fixed", "wont-fix", "closed", "by-design", default: "fixed") |

### ado pr threads

Comment threads.

**Class:** R (Read)

```text
ppdo-cli ado pr threads [options] <pr>
```

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--all` | Include system threads (votes, pushes) |

### ado pr update

Edit a pull request's title or description, or draft/publish it.

**Class:** W (Write)

```text
ppdo-cli ado pr update [options] <pr>
```

| Argument | Description |
|---|---|
| `pr` | PR id or its dev.azure.com URL |

| Option | Description |
|---|---|
| `--title <title>` |  |
| `--description <@file.md\|text>` | Markdown body (max 4000 characters) |
| `--draft` | Make it a draft |
| `--publish` | Publish a draft |

## ado user

### ado user get

A user by email, UPN or full display name.

**Class:** R (Read)

```text
ppdo-cli ado user get [options] <email|upn|name|me>
```

a user by email, UPN or full display name ('me' for the signed-in account)

Returns id, name, upn, mail, descriptor (the subject descriptor), active, kind (User or Group) and `object_id` (Entra). Matching is exact: part of a name finds nobody.

<!-- Generated from `ppdo-cli --help` (version 1.0.0-beta.0). Regenerate instead of editing the command sections by hand. -->
