# Claude Code skills for small, readable changes

A project-scoped setup for Python engineering. Routine work stays in the main session. Claude loads the relevant skill when needed. You can also invoke it by name.

## Use in a repository

1. Open a shell at the extracted repository root and start `claude`. Run `/skills` to see the project skills. An example first request is `/tidy-first Add support for the new CSV header in the sweep reader.`
2. To apply the setup to an existing project, merge the skill directories under `.claude/skills/` into the target's `.claude/skills/`. Merge `AGENTS.md` with its existing project rules. Add the import line `@AGENTS.md` to the project's `CLAUDE.md` if it is missing. Keep existing project instructions and CCE integration.
3. When upgrading an earlier installation, retire its active “every edit must use orchestrate” directive wherever it was installed, including user-level Claude instructions if applicable. `/memory` in Claude shows the loaded instruction files. Explicitly reconcile any duplicated rules or same-named skills.

For a new repository, copying `.claude/`, `AGENTS.md`, and `CLAUDE.md` is sufficient. Include the hidden `.claude` directory when copying. An OpenCode project that already loads `AGENTS.md` can read the same task-specific skill files through the routing table. Keep project-specific GIS, data-handling, and research requirements in the target repository when merging.

## Where a rule belongs

Use `AGENTS.md` for decisions every task must honor, including implementation priorities, data sensitivity, and approval before destructive or expensive actions. Use a skill for procedures that depend on the files or systems being changed. For example, the approval rule applies before deleting a volume in any task. Compose health checks belong in `project-ops`, where they apply to service changes. `CLAUDE.md` imports the shared rules with `@AGENTS.md`.

## Skills

| Command | Use it for |
| --- | --- |
| `/clean-code` | Implement or review the smallest readable change and remove complexity introduced by the patch. |
| `/tidy-first` | Decide whether a small structural edit will make a specific behavior change easier. |
| `/python-style` | Apply Google Python style and the dependency, configuration, and logging rules. |
| `/oop-design` | Choose a function, class, or interface from actual callers, invariants, and substitution requirements. |
| `/python-checks` | Run project checks and report exact outcomes for Ruff, formatting, mypy, and tests. |
| `/api-and-storage` | Change FastAPI routes, OpenAPI contracts, persistence, or Alembic migrations. |
| `/project-ops` | Write and verify Compose services, Bash scripts, Dockerfiles, and Make targets. |
| `/ocr-documents` | Preserve OCR layout, page provenance, and partial-extraction diagnostics. |
| `/vision-segmentation` | Keep tile splits independent and trace predictions, prompts, metrics, and overlays to their inputs. |
| `/agent-report` | Produce the numbered OpenCode implementation report from the current diff and verification evidence. |

## Python tooling

The checks skill follows the target project's CI. For a new Python project, it includes a [starter configuration](.claude/skills/python-checks/assets/pyproject.toml.example) and [pinned tools](.claude/skills/python-checks/assets/requirements-quality.txt). Merge the TOML into the target's `pyproject.toml`, set both Python targets to the lowest supported version, and install the pins in the project's virtual environment. The starter targets Python 3.11, uses an 80-column Ruff formatter, selected Google docstring checks, and strict mypy.

From the target root, after copying the skills and merging the starter settings:

```sh
python -m pip install -r .claude/skills/python-checks/assets/requirements-quality.txt
python -m ruff check .
python -m ruff format --check .
python -m mypy src/my_package
```

Replace `src/my_package` with the actual import package or configure mypy's `files`. Install the project's existing test dependencies and run its usual test command. The tooling preset is optional.

## Migration from the uploaded setup

The original `CLAUDE.md` required every code change to pass through `/orchestrate`. The new rules allow direct implementation, use scoped checks, and retain the original emphasis on honest errors, verified outcomes, and removing unused code.

The [original archive](legacy/claude-code-main.zip) contains the 29 specialist agents, the `orchestrate`, `debt`, and `handoff` skills, and the four JavaScript workflows, with their original instructions and paths. It is included for selective migration or rollback. The active setup has no dependency on these workflows.

## References

[Claude Code skills](https://code.claude.com/docs/en/skills) · [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) · [Kent Beck on separating structural and behavioral changes](https://www.oreilly.com/library/view/tidy-first/9781098151232/ch16.html) · [Ruff configuration](https://docs.astral.sh/ruff/configuration/) · [Running mypy](https://mypy.readthedocs.io/en/stable/running_mypy.html)
