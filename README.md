# issue-pipeline-skill

> **Superseded.** This skill was migrated into
> [`ai-skills-git`](../ai-skills-git) as **`git-pipeline`** (batch/stacks) and
> **`git-issue`** (single issue), with shared phase skills
> (`git-assess`, `git-plan`, `git-implement`, `git-pr`) and
> remotes-aware **`git-worktree`**.
>
> Install/use: `~/Claude/ai-skills-git` → `./scripts/install-cursor.sh` or
> Claude plugin. Remove old copies of `~/.claude/skills/issue-pipeline` so
> agents do not load both.
>
> See `ai-skills-git/PIPELINE_PLAN.md` for the migration map. This tree is kept
> for history; new work happens in `ai-skills-git`.

---

Autonomous issue pipeline skill for Claude Code and compatible runtimes.

Takes GitHub issue numbers and processes each one end-to-end through a complete development lifecycle: triage, plan, review, implement, review, fix, PR, PR review, merge. No manual orchestration required.

**Zero-config.** On first run, the skill scans your project and CLAUDE.md, infers your conventions, and asks you to confirm. No manual setup needed.

---

## Prerequisites

- A GitHub repository with issues
- `gh` CLI or MCP GitHub tools
- Claude Code (or a compatible runtime)

---

## Installation

Choose one of three locations depending on your needs.

### User-level (available to all your projects)

```bash
# Clone or copy to your user skills directory
cp -r issue-pipeline-skill ~/.claude/skills/issue-pipeline/
```

### Project-level (scoped to a single repo)

```bash
# Clone or copy into your project
cp -r issue-pipeline-skill skills/issue-pipeline/
```

### Cross-runtime (available to any compatible agent runtime)

```bash
# Clone or copy to the shared agents directory
cp -r issue-pipeline-skill ~/.agents/skills/issue-pipeline/
```

---

## Usage

```
/issue-pipeline #1 #2 #3
```

Or invoke programmatically via the Skill tool.

---

## How Customization Works

The skill uses a three-layer convention system:

1. **CLAUDE.md** (scanned first) -- your explicit, intentional rules. Highest priority.
2. **Project code** (scanned second) -- conventions inferred from actual patterns in your codebase.
3. **`.issue-pipeline.yml`** (saved result) -- the user-confirmed merge of both sources.

### First run

1. Reads your CLAUDE.md for explicit rules.
2. Scans your codebase for patterns (interfaces, state classes, test files, directory structure, commit history).
3. Merges both -- CLAUDE.md rules take priority.
4. Presents **conflicts** (where code diverges from CLAUDE.md) for your decision.
5. Presents **all conventions** for confirmation.
6. Saves confirmed conventions to `.issue-pipeline.yml`.

### Subsequent runs

Loads `.issue-pipeline.yml` directly. Delete the file to re-run setup.

If CLAUDE.md changes between runs, only new conflicts are surfaced.

---

## What the Skill Infers

| Convention | How It's Detected |
|---|---|
| Tech stack | Dependency manifests (`build.gradle.kts`, `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`) |
| Interface naming | Pattern detection from `interface`/`abstract class`/`trait`/`protocol` declarations |
| State pattern | Existing state/ViewModel/store class variant patterns |
| Layer structure | Package/directory names (`data/`, `domain/`, `ui/`, `repository/`, `network/`, `api/`, `service/`) |
| Import boundaries | Module dependency analysis |
| Test framework | Import statements in test files (`pytest`, `junit`, `kotlin.test`, `jest`, `vitest`, etc.) |
| Commit format | Recent git history (`git log --oneline -20`) |
| Lint tools | Configuration file detection (`.ruff.toml`, `.eslintrc*`, `detekt.yml`, `biome.json`, etc.) |
| Build/test commands | Script files, Makefiles, CI workflow steps |

---

## Example CLAUDE.md Sections

The pipeline picks up explicit rules from your CLAUDE.md. A minimal example:

```markdown
## Architecture Rules
- Layer order: UI -> ViewModel -> Repository -> Network. No skipping.
- All repositories must have an `IXxxRepository` interface.
- State pattern: sealed class with Idle/Loading/Success/Error variants.

## Naming Conventions
- snake_case for file names, PascalCase for classes
- Interface prefix: `I`

## Test Rules
- commonTest uses kotlin.test, androidTest uses JUnit4
- All test fakes must implement the corresponding interface

## Security Rules
- Use DataStore + cryptography-kotlin for credentials
- EncryptedSharedPreferences is deprecated -- never use

## Sandbox Constraints
- Add `--no-daemon` to all Gradle commands
```

---

## Greenfield Projects

If your project has minimal code or no CLAUDE.md, the skill still works:

- Infers what it can from whatever code exists.
- Skips categories with nothing to infer.
- Uses generic best-practice checks for undetermined categories.
- Suggests re-running convention setup as the project matures.

---

## Fixed Conventions

The following behaviors are baked into the skill and are not configurable in v1:

| Behavior | Value |
|---|---|
| GitHub labels | `pipeline/in-progress`, `pipeline/awaiting-merge`, `pipeline/skipped`, `pipeline/failed` |
| Branch naming | `worktree-pipeline-issue-NNN-<slug>` |
| Plan file location | `docs/superpowers/plans/` (with fallback) |
| Merge method | squash |
| PR format | conventional commits |

---

## File Structure

```
issue-pipeline-skill/
├── SKILL.md                          # Main skill definition and pipeline logic
├── triage-prompt.md                  # Subagent prompt for Phase 0 triage
├── reviewer-prompt.md                # Subagent prompt for Phase 6 code review
├── plan-reviewer-prompt.md           # Subagent prompt for Phase 4 plan review
├── implementer-prompt.md             # Subagent prompt for Phase 5 implementation
├── templates/
│   ├── assessment-comment.md         # GitHub issue comment template (Phase 2)
│   ├── completion-report.md          # Pipeline completion report template
│   ├── pr-body.md                    # Pull request body template (Phase 8)
│   └── review-summary.md            # PR review summary comment template (Phase 8)
├── README.md
└── LICENSE
```

---

## License

Apache-2.0
