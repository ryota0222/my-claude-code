---
name: commit
description: Creates Japanese commit messages that follow the Conventional Commits specification. Use when creating a commit, when `/commit` is run, or when the user asks for a commit message ("コミットメッセージ"). Analyzes the git diff and generates an appropriate type, scope, and Japanese description.
---

# Conventional Commits (Japanese output)

## Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

## Type

| Type | Purpose |
| --- | --- |
| `feat` | Adding a new feature |
| `fix` | Fixing a bug |
| `docs` | Documentation-only changes |
| `style` | Changes that do not affect the meaning of the code (whitespace, formatting, etc.) |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `perf` | Performance improvement |
| `test` | Adding or correcting tests |
| `build` | Changes to the build system or external dependencies |
| `ci` | Changes to CI configuration files or scripts |
| `chore` | Other chores that fit none of the above (version bumps, etc.) |

## Procedure

**Always run `git diff --staged --stat` and `git status` first**, then follow this flow.

### Step 1: Check for staged files

- Staged files **exist** → go to Step 2a
- Staged files **do not exist** → go to Step 2b

### Step 2a: Commit the staged files (whether or not an argument was given)

1. Review the staged changes with `git diff --staged`
2. Plan the commit against **those files only** (do not stage anything else)
3. Present the **commit plan** to the user and ask for approval:
   - The list of files to be committed
   - The proposed commit message
4. Run `git commit` once the user approves

### Step 2b: Analyze unstaged changes and propose a split

1. Explore the unstaged changes with `git status` and `git diff`
2. When an argument is given (`/commit <description>`), narrow down to the files related to that argument
3. Analyze the changes and present a **proposal that splits them into appropriately sized commits**:
   - The list of files for each commit
   - The proposed message for each commit
   - The rationale for the split (per feature, per fix, etc.)
4. Once the user approves (or asks for revisions), run `git add <files>` → `git commit` in the approved order
5. When there are multiple commits, run them one at a time in order

## Common Rules

- Write in **Japanese**
- `scope` is not required. Include it when it makes the commit easier to understand
  - In a multi-language repository, name the language that was changed (`kotlin`, `typescript`, etc.)
- Do not end `description` with a period, because it has a length limit
- The verb in `description` may be present tense, past tense, or noun form (体言止め)
- Write `body` as grammatically correct Japanese prose with appropriate punctuation

## When to Write a Body

**By default, write the header line only — no `body`.** Write a `body` only in these cases:

- `fix`: always (state why the bug occurred)
- Any type, when a **why / why not** cannot be read from the diff or the `description` (e.g. why this approach was chosen, why an obvious alternative was not taken)

Do not add a `body` just to describe the background or summarize the change.

## Body Length Guidelines

| Target | Guideline |
| --- | --- |
| Single line | Wrap at 38 full-width characters (76 columns) |
| Whole body | 1-2 lines (up to about 76 full-width characters) |
| Upper bound | 3 lines or more means it is too long — narrow it to the reason only |

The wrap width keeps the whole line under 80 columns even after `git log` indents it by 4 spaces. Count a full-width character as 2 columns.

- **Include**: only the reason (why / why not) that cannot be read from the diff
- **Exclude**: an enumeration of what was changed, background explanations, and anything the `description` already says

## Rules per Type

### feat (adding, changing, or removing a feature)

- `description` states which feature was added, changed, or removed
- `body` is omitted as a rule. Include it only when a why / why not cannot be read from the diff

```
feat(kotlin): トークンを取得するエンドポイントを追加
```

```
feat(kotlin): リクエストのフィールドにタイムゾーンを追加

タイムゾーンを含めて発着時刻を計算する必要があるため。
```

### fix (bug fix)

- `description` states which bug was fixed
- `body` is **required**. State why the bug occurred

```
fix(kotlin): 外部APIへのリクエストが失敗するバグを修正

必要なリクエストパラメーターが設定されていなかった。
```

### refactor (refactoring)

- A change that reorganizes internal structure without altering the behavior of interfaces or endpoints
- For IaC, this covers changes that do not alter the infrastructure configuration
- `description` states how the code was changed
- `body` is written only when the motivation (why) cannot be read from the `description` or the diff

```
refactor(kotlin): メソッド名を変更

処理の内容を正しく表現できていなかったため。
```

```
refactor(kotlin): 未使用変数を削除
```

### Examples of other types

`docs` / `chore` / `test` / `build` / `ci` / `style` / `perf` follow the default: header line only.

```
docs: CLAUDE.mdを更新した
chore: アプリバージョンを変更した
test: useAppIconのユニットテストを追加
```
