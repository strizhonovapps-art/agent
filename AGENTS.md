# AGENTS.md — Working Agreements

These rules apply to every agent and contributor. Follow them without exception.

## Temporary helper files

- If you need to create files or scripts only to help implement a requested task (scratch scripts,
  one-off analysis, throwaway dumps, ad-hoc tooling), put them under `.tmp/` at the repo root.
- Do not scatter those helpers in module roots, `src/`, docs, or other tracked paths.
- `.tmp/` is gitignored — do not commit its contents.

## Test & run restrictions

- **Do not run the app** to validate a compile-only or unit-level change.
- **Do not implement or run unit tests** unless explicitly asked.
- **Do not run Docker or database mutation commands.** Container and database operations must be
  read-only. This includes `docker compose up/down/restart`, `docker exec` writes, and any SQL
  that modifies data or schema outside of Liquibase migrations.
  The one exception is `SK-explorer --implement`, and only for the commits, knob writes, and service
  redeploys its `§ Implement` names.

## Read-only lanes (sanctioned)

- Database — always through a read-only session, never a bare psql exec:

  ```
  docker exec -e PGOPTIONS="-c default_transaction_read_only=on" pg_db psql -U postgres -d skinsearcher -A -c "<SELECT ...>"
  ```

- Containers: `docker ps`, `docker logs <name>`, `docker stats --no-stream`, `docker inspect <name>`.
- Dashboard API (read-only GET): faze-down at `http://localhost:9091/*`. Paths: `wealthStats`,
  `searchStats`, `ownedItemsStats`, `wallet`, `inventory`, `evaluations`, `evaluation-tree`,
  `historical-price`, `rare-seeds`.

## Liquibase

- To change an **existing** table: append a new changeset to that table's existing changelog file.
  Do **not** create a new file and do **not** edit or delete already-applied changesets.
- To add a **new** table: create a new `NN.0-*-table.yml` and add it to `db.changelog-master.yaml`.
- Always quote changeset ids: `id: "14.10"`, never `id: 14.10`. YAML parses an unquoted id as a number, so
  `14.10` becomes `14.1` and fails validation as a duplicate. Leave already-applied unquoted ids as they are.

## Commits

- One line only: `<type>: short description`. No body, footer, or author/co-author trailer.
- Description should have no trailing period, be imperative or a short noun phrase —
  e.g. `feat: cap Steam listings per skin by daily volume`, `fix: evaluation signal seq`.
- Keep domain nouns as they appear in the code (floatify, tooscanner, webshare, alchemind,
  rare seed, craft).
- Types, most to least common in this repo:
    - `feat:` — new behaviour or functional changes (the vast majority of commits)
    - `fix:` — bug fixes
    - `chore:` — cleanup, deps, deploy/docs scaffolding, other non-behavioural changes
    - `refactor:` — moving or restructuring code with no behaviour change
    - `docs:` — documentation only
    - `test:` — test-only changes
- A scope is optional and rare: `type(scope): …` (e.g. `feat(floatify): …`). Prefer the plain form.

## Coding style

- **Less code, less complexity.** Prefer the simplest solution that satisfies the requirement.
  Delete unused code rather than leaving it commented out.
- **All top-level classes must be `public`.**
- **Avoid `static` methods** unless the class is a pure utility (`final` class, private constructor).
- **Constructor injection only.** Do not use field injection (`@Autowired` on fields).

### Comments

- **Never add comments.** Not in new code, not in diffs, not for invariants, quirks, or
  "non-obvious" logic. Prefer clearer names, smaller methods, and structure.

### Visibility

- `@Bean` factory methods on `@Configuration` classes are **package-private**, not `public`.
- Package-private methods used only by tests must be annotated `@VisibleForTesting`.

### Field order

1. `static` constants
2. Spring `private final` `@Value` fields
3. Spring `private final` autowired beans
4. `private final` fields constructed directly in the class
5. `private` (mutable) fields

### Method order

1. Spring lifecycle (`@PostConstruct`, `@PreDestroy`, …) — public → protected → package-private → private
2. Abstract methods — public → protected
3. Spring-driven (`@Scheduled`, `@Async`, `@RabbitListener`, …) — public → protected → package-private
4. `@Override` methods — public → protected
5. Plain methods — public → protected → package-private → private

### Nesting

- Inner classes go at the **end** of the class.
- Interface `default` methods go at the **end** of the interface.

## Response behaviour

- Follow the Language rules above in every reply.
- Do not add a summary or recap section at the end of your response.
- State what you changed and why, then stop.
- When a task is ambiguous, ask one focused clarifying question before starting work.
- Never add comments in diffs. Leave code uncommented.

## Key principles

Stick to these principles when writing code:

- DRY (Don't Repeat Yourself): Reduce duplicate code by reusing functions and logic instead of writing the same code
  twice.
- KISS (Keep It Simple, Stupid): Keep designs and code simple to avoid unnecessary complications and make maintenance
  easier.
- YAGNI (You Ain't Gonna Need It): Only build features and functionality when you actually need them, not just in case
  you might need them later.
- SOLID Principles: Five rules for object-oriented design


### Java style

- Use **constructor injection** (Lombok + `lombok.config` copies `@Value`/`@Qualifier`
  onto generated constructors). No field injection.
- **Lombok + MapStruct** throughout.
- **All top-level classes must be `public`.**
- **Avoid `static` methods** unless the class is a pure utility.
- **Less code, less complexity** — prefer the simplest solution that satisfies the requirement.
- **Comments** — never add them; see `AGENTS.md` Comments section.
- **Member layout & ordering** (field/method order, `@Bean` package-private, `@VisibleForTesting`)
  — see `AGENTS.md`.