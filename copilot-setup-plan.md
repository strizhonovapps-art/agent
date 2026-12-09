# GitHub Copilot configuration: file setup instructions

These are instructions for the agent that creates the files. They cover only files: what to create, where, and what to put in each. Settings that a person must change in a UI are listed in the footer and are not part of this task.

Target surfaces: Copilot on GitHub.com (Chat, cloud agent, code review), Copilot CLI and JetBrains IDEs. The files are used with both Anthropic Claude and OpenAI GPT models, so write them to work with both (see "Writing rules").

Paths are relative to the repository root unless they start with `~`. On Windows, `~` means `%USERPROFILE%`.

## Step 1: Repository-wide instructions

**Create:** `.github/copilot-instructions.md`. Every target surface reads this file, so it is the main one.

**Put in:**
- A two-line project summary.
- The stack, with versions.
- The exact build, test and lint commands.
- Conventions that aren't obvious from the code, each with a short reason.
- Boundaries, such as "ask before editing `db/migrations/`".

**Leave out:**
- Anything a linter or formatter already enforces.
- What the agent can see by reading the repo, like a file tree or architecture tour.
- Links to other repos or external style guides. Copilot may not follow them, so copy the actual rule in.
- Response length or style rules, such as "answer in under N characters".
- Task-specific steps.
- Secrets.

**Size:** at most 2 pages. GitHub's code-review tutorial suggests starting with 10–20 instructions, and Anthropic advises under 200 lines.

```markdown
# Project
Order service: REST API for … (1–2 sentences)

## Build and test
- Build: `dotnet build`. Test: `dotnet test` (run before calling a change done).

## Conventions
- Log through `ILogger<T>`; logs are shipped to … so console output is lost.
- New endpoints go in `src/Api/Endpoints/`, one file per resource.
```

Docs:
- [GitHub – repository instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions)
- [GitHub – repository instructions in your IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/configure-custom-instructions/add-repository-instructions-in-your-ide)
- [GitHub – about custom instructions](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)
- [GitHub – code review tutorial](https://docs.github.com/en/copilot/tutorials/customize-code-review)

## Step 2: Path-specific instructions

**Create:** `.github/instructions/<topic>.instructions.md`, one file per area, for example `tests.instructions.md` or `frontend.instructions.md`.

```markdown
---
applyTo: "**/*.test.ts,**/*.spec.ts"
excludeAgent: "code-review"   # optional: "code-review" or "cloud-agent"
---
- Use Vitest and the fixtures in `test/fixtures/`; don't hit the network.
```

**Put in:** rules that only matter for one language, folder or file type.

**Leave out:**
- Anything already in the repo-wide file. Both files load together, so repeating it just duplicates text.
- Globs that overlap with rules that disagree.

**Where it works:** the cloud agent, code review, the CLI and JetBrains. Copilot Chat on GitHub.com doesn't read these files. The CLI uses a file only when its `applyTo` matches a file it's working on.

Docs:
- [GitHub – repository instructions (path-specific section)](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions)
- [GitHub – CLI instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions)

## Step 3: AGENTS.md and CLAUDE.md

**Default: don't create them.**
- Every surface that reads `AGENTS.md` or `CLAUDE.md` also reads `.github/copilot-instructions.md`, so a second file only duplicates or contradicts it.
- JetBrains Chat and Copilot Chat on GitHub.com don't read them at all.
- The model in use doesn't change which files load. A Claude model in Copilot reads the same `copilot-instructions.md` as a GPT model.

**Exceptions:**
- **The user also runs Claude Code directly:** create `CLAUDE.md` whose only line is `@.github/copilot-instructions.md`. Copilot's CLI, cloud agent and code review also read `CLAUDE.md`, so put nothing else in it.
- **The user also runs Codex:** create `AGENTS.md`. Keep shared rules in one place, and never let `AGENTS.md` and `copilot-instructions.md` disagree.

Docs:
- [GitHub – custom instructions support](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [Claude Code – memory and imports](https://code.claude.com/docs/en/memory)
- [Codex – AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## Step 4: Personal instructions (outside the repo)

**Create:** `~/.copilot/copilot-instructions.md`. Copilot CLI reads it. You can also add topic files as `~/.copilot/instructions/<topic>.instructions.md`.

**Optional, for the cloud agent:** in the user's dotfiles repository, put the same file at `.copilot/copilot-instructions.md`. The cloud agent reads it only in cloud-sandbox sessions.

**Put in:** preferences that hold in every repo. Examples: "I'm on Windows, give PowerShell commands", which language to explain in, or "state trade-offs briefly before large changes".

**Leave out:**
- Project rules.
- Secrets.
- Anything that contradicts team rules. The CLI merges all levels with no defined order.

Docs:
- [GitHub – CLI instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions)
- [GitHub – personalize cloud sessions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/personalize-cloud-sessions)

## Step 5: Agent skills

**Create:** `.github/skills/<skill-name>/SKILL.md`, with optional `scripts/`, `references/` and `assets/` subfolders.
- For personal skills, use `~/.copilot/skills/<skill-name>/SKILL.md`.
- Use `.github/skills`. The CLI also reads `.claude/skills` and `.agents/skills`, but `.github/skills` is the folder every surface is documented to read.

```markdown
---
name: release-checklist
description: Prepares a release by bumping the version, updating CHANGELOG.md and drafting notes. Use when asked to cut, prepare or tag a release.
---
1. Run `scripts/bump-version.ps1 <version>`.
2. …
Versioning rules: [references/versioning.md](references/versioning.md)
```

**Frontmatter:**
- `name`: lowercase letters and hyphens, at most 64 characters, the same as the folder name. Avoid "claude" and "anthropic"; Anthropic reserves them.
- `description`: at most 1,024 characters, in the third person. Say what the skill does and when to use it, and include the words a request would contain.
- Optional fields:
  - `license`.
  - `allowed-tools`. Don't pre-approve shell or bash.
  - `disable-model-invocation: true` for a skill that should run only when the user types `/name`.

**Put in:** a multi-step procedure that repeats, one default approach, checklists, exact commands, and scripts for the deterministic parts.

**Leave out:**
- Always-on rules. Those belong in instructions.
- Long background material in the body. Move it into reference files linked directly from SKILL.md, one level deep.
- Dates or other details that go stale.

**Size:** keep the body under 500 lines.

**Where it works:** the cloud agent, code review and the CLI. JetBrains support is in preview.

Docs:
- [GitHub – about agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- [GitHub – add skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)
- [GitHub – CLI skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Anthropic – skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Anthropic – skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

## Step 6: Custom agents

**Create:** `.github/agents/<name>.agent.md`. For personal agents, use `~/.copilot/agents/<name>.agent.md`.

```markdown
---
name: reviewer
description: Reviews current changes for bugs and convention violations without editing files. Use when asked to review a diff or PR.
tools: ["read", "search"]
---
Report findings most severe first, each with file:line and a suggested fix. If there are none, say so.
```

**Frontmatter:**
- `description` is required.
- `tools` takes the aliases `read`, `search`, `edit`, `execute`, `web`, `agent` and `todo`.
- Leave `target` unset so the agent works everywhere.
- The body can be at most 30,000 characters.

**Put in:** one narrow role, a restricted tool list, the output format, and what "done" looks like. To stop an agent from editing, limit its tools; a "don't edit" instruction is not a permission boundary.

**Leave out:**
- `model`, unless the role really needs a particular model.
- The repo rules, which load anyway.

**Watch out:** in the CLI, an agent that runs as a subagent gets no repo instructions unless its frontmatter sets `include-custom-instructions: true`.

**Where it works:** the cloud agent and the CLI. JetBrains support is in preview.

Docs:
- [GitHub – about custom agents](https://docs.github.com/en/copilot/concepts/customizations/custom-agents)
- [GitHub – create custom agents](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents)
- [GitHub – configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [GitHub – CLI custom agents](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli)
- [GitHub – custom agents in your IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-custom-agents)

## Step 7: Prompt files

**Don't create them.**
- Among the target surfaces, prompt files work only in JetBrains, and only in preview.
- Write a skill with `disable-model-invocation: true` instead. The user runs it as `/name`, and it also works in the CLI and the cloud agent.

Docs:
- [GitHub – prompt files](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files)

## Step 8: Organization custom agents (only if the user owns a GitHub organization)

**Create:** `agents/<name>.agent.md` in the organization's `.github-private` repository, or in `.github` if it has no `.github-private`. Use the same format as Step 6. If a repo has an agent with the same name, the repo's agent wins.

Docs:
- [GitHub – prepare for custom agents](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents)

## Writing rules for all files (Claude and GPT)

GitHub's docs decide file names, folders, frontmatter and what loads where. The Anthropic and OpenAI guides decide how to write the text. Write to what both vendors agree on:

1. **Use plain Markdown:** headings and short bullets. XML tags are optional, for example to wrap examples.
2. **Use plain, calm wording.** Don't use CAPS, "CRITICAL" or "MUST" for emphasis; Anthropic says current Claude models over-apply rules written that way.
3. **Avoid contradictions, and give each rule one home.** Copilot merges files with no precedence order. Anthropic says Claude then picks one rule arbitrarily. OpenAI says GPT-6 is more sensitive to instructions in skills and AGENTS.md, and may stop work when they conflict.
4. **Give the reason and the scope for each rule.** Claude generalizes from the reason, and newer Claude models apply rules literally.
5. **Say what to do, not only what to avoid.** Be concrete: real commands, paths and versions.
6. **Keep it lean.** Include only what the model can't infer from the repo; every line costs attention.
7. **Leave out anything model-specific:**
   - "You are Claude/GPT"
   - thinking triggers or reasoning-effort instructions
   - fixed answer lengths
   - vendor-only tool names (describe the intent instead)

Sources:
- [Anthropic – prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Claude Code – best practices](https://code.claude.com/docs/en/best-practices)
- [OpenAI – prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)
- [OpenAI – GPT-6 guidance](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra)

## Claude best practices in detail

This section is from Anthropic's docs and engineering blog. Apply it while writing the files in Steps 1–8. Where Claude models disagree with each other, it gives a wording that works for all of them and for GPT.

### Instruction files (`copilot-instructions.md`, `*.instructions.md`, AGENTS.md)

**Deciding what goes in:**
- **Two-question test.** Before writing a line, ask: "Could the agent find this by reading the code?" and "Would it actually go and look?" If both answers are yes, leave the line out.
- **What earns a line:**
  - the exact test, typecheck and lint commands, including how to run a single test file;
  - places where the code misleads, such as a legacy pattern not to copy;
  - decisions that aren't recorded in the repo;
  - anything the user has had to correct twice.
- **Add rules from evidence, not up front.** Add a rule when:
  - the agent makes the same mistake a second time;
  - code review catches something the agent should have known;
  - the user re-types the same correction.
- **Move content to the right place as it grows:**
  - A procedure pasted three times becomes a skill (Step 5).
  - A rule for one area becomes a path-specific file (Step 2).
- **Drop outdated habits.** Remove lines like "think hard", "keep going / don't be lazy", "use subagents to save context", IMPORTANT and ALL CAPS, and descriptions of the architecture.

**Writing each rule:**
- **List the check command, not the virtue.** Write "Run `npm test` and `npm run typecheck`", not "always typecheck". The most useful single line is the command that gives a pass/fail result.
- **Ask for evidence.** Tell the agent to report the command it ran and its result, not just "all tests pass".
- **Write rules that hold for the whole task.** The agent doesn't re-read the file later, so write "Run the tests after every edit", not "Run the tests".
- **State the scope.** Newer Claude models apply rules literally and don't generalize from one case to another. Write "every endpoint, not just new ones".
- **Avoid "never" for things that are only usually wrong.** Newer models treat "never" as absolute. Write "Ask before deleting files" rather than "Never delete files", and add the reason.
- **Keep approval rules narrow.** A broad "ask before X" rule makes the model hold back on routine work too. List the routine steps that need no approval.
- **Don't write "you own this codebase".** That wording leads to unrequested refactors, and a scope rule doesn't cancel it.

**Organizing the file:**
- **Put the most important rules first.** Long files can be truncated.
- **Group rules under Markdown headings,** one bullet per rule.
- **Remove contradictions.** When two rules conflict, the model picks one arbitrarily.
- **Prefer prose over enforcement only for preferences.** If a rule keeps being missed no matter how it's worded, it needs enforcement: tool limits on a custom agent, or a hook. More emphasis won't fix it.

### Reducing hallucinations: lines to include in `copilot-instructions.md`

Anthropic lists techniques for reducing hallucinations; they reduce the problem but don't remove it. Turned into standing instructions that suit both Claude and GPT:

```markdown
## Accuracy
- Before answering a question about the code, open and read the relevant files. If you haven't read a file, say so instead of guessing what it contains.
- If you don't know or the repo doesn't say, say that. "I don't know" is an acceptable answer.
- Base claims about this project on files you have read, and name the file (and line) for each claim. Drop a claim you can't point to.
- Don't invent APIs, config keys, CLI flags or package names. Check that they exist in the repo, the lockfile or the installed package first.
- Implement the real logic, not values that only make the tests pass. If a test looks wrong, report it instead of editing or deleting it.
- When the work is done, run the tests, type-checker or build for what you changed, and report the command and its result. A syntax-only check doesn't count. If you couldn't run a check, say which one and why.
```

**Why these lines and not others:**
- **Use the verification line exactly as written.** It names a real check and asks for the result. That suits both families: Sonnet 5.5 and Haiku 5.5 sometimes report unchecked work as done, while Opus 5 over-verifies when told to "double-check everything".
- **Pick one default for acting versus suggesting, and write it down.** For example: "When asked to fix something, make the change. When asked for ideas or a plan, give them and stop until told to go ahead."
- **Add a line about reversible actions:** "Take local, reversible actions freely. Ask first before destructive or shared actions such as force-pushing, dropping tables or posting to PRs. Don't bypass safety checks like `--no-verify`."
- **Add a scope line, so the agent doesn't over-engineer:** "Change only what the task needs. Don't add features, refactors, comments on untouched code, defensive handling for impossible cases, or helpers for one-time operations. Mention extra ideas at the end instead."

### Skills (SKILL.md)

**Writing the frontmatter:**
- **Put the key use case first in `description`.** Listings truncate long descriptions.
- **If a skill triggers too often,** make its description more specific, or set `disable-model-invocation: true`.
- **Naming:** a gerund is preferred, for example `processing-pdfs`. Avoid `helper`, `utils` and `data`.

**Writing the body:**
- **Match freedom to fragility:**
  - High freedom: prose heuristics, where many approaches are valid.
  - Medium freedom: pseudocode or a parameterized template.
  - Low freedom: an exact script with "run this command unchanged", for fragile operations.
- **Give one default approach plus an escape hatch,** not a menu of tools or libraries.
- **For multi-step work,** include a copyable checklist (`- [ ] Step 1 …`) that the agent ticks off.
- **Feedback loops:** validate, fix, repeat, and continue only when validation passes. The validator can be a script or a reference document such as a style guide.
- **For batch, destructive or high-stakes operations,** use plan → validate → execute. The agent writes a plan file (for example `changes.json`), checks it with a validator script, then applies it.
- **Use input/output example pairs,** and say whether a template is strict or a sensible default.
- **Put the most important instructions near the top.** Write them as rules for the whole task.
- **Formatting:**
  - Forward-slash paths only.
  - Descriptive file names, like `form_validation_rules.md`, not `doc2.md`.

**Bundled scripts:**
- Use scripts for deterministic steps; only their output enters the context.
- Handle errors inside the script instead of leaving them for the agent.
- Comment the reason for each constant.
- List required packages rather than assuming they're installed.
- Say whether the agent should run a script or read it as reference.

**Testing:**
- **Build evaluations before writing much text.** Run 3 realistic tasks without the skill, note the failures, then write the minimum that fixes them.
- **Two-instance testing.** One session writes and refines the skill; a fresh session uses it on real tasks. Bring what you observe back to the first.
- **Watch how the agent uses the skill.** A file it reads every time belongs in SKILL.md. A file it never reads can be removed.
- **Test with a Claude model and a GPT model.**
- **Security:** install skills only from trusted sources, and read their scripts first.

### Custom agents (`*.agent.md`)

**Scope and description:**
- **One focused job per agent.** Write its description so that only one agent could match a request. If a person couldn't choose between two agents, the model can't either.
- **Write the description like a note for a new teammate:** when to use the agent, what it receives, what it returns. To encourage automatic delegation, include "use proactively" in the description.

**The body:**
- **The body is the agent's whole system prompt,** and the agent doesn't see the chat history. Restate any rule it must follow.
- **Use the structure of Anthropic's example agents:**
  1. "When invoked: 1… 2… 3…"
  2. A checklist.
  3. An output format grouped by priority: Critical, Warnings, Suggestions.
- **Briefing format for agents that delegate:** objective, output format, which tools or sources to use, and clear task boundaries. Vague briefs cause duplicated work and gaps.
- **For review agents,** give a concrete severity threshold, or ask for every finding with a confidence level. Newer Claude models follow "only high-severity" so literally that they miss real issues. Also tell reviewers to skip style; a reviewer asked to find problems always finds something.

**Tools and delegation:**
- **Restrict tools.** A read-only reviewer gets `tools: ["read", "search"]`. The platform enforces this; a "don't edit" line in the prompt is not enforced.
- **Delegate only what's worth it.** A subagent is not smarter, only parallel and fresh. Don't use one for work that takes a few tool calls, or just to double-check.

### Context

- **Write at the "right altitude":** neither brittle step-by-step logic nor vague advice.
- **Use the smallest set of information that fully specifies the behavior.** Minimal is not the same as short.
- **A few diverse, canonical examples beat a long list of edge-case rules.**
- **Point to files by path** rather than pasting their content. The agent loads them when needed, and long contexts degrade recall.
- **The prompt's own style shapes the output.** Write the files in the plain, structured style you want back.

Sources (Anthropic docs):
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- [Increase output consistency](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/increase-consistency)
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) · [Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) · [Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) · [Sonnet 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) · [Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)
- [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [Claude Code – best practices](https://code.claude.com/docs/en/best-practices) · [memory](https://code.claude.com/docs/en/memory) · [skills](https://code.claude.com/docs/en/skills) · [subagents](https://code.claude.com/docs/en/sub-agents) · [features overview](https://code.claude.com/docs/en/features-overview)

Sources (Anthropic engineering blog):
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Writing effective tools for agents](https://www.anthropic.com/research/writing-tools-for-agents)
- [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)
- [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)

## Which surfaces read which files

✓ supported · P preview · ✗ not supported · — not documented

| File | GitHub.com Chat | Cloud agent | Code review | CLI | JetBrains |
|---|---|---|---|---|---|
| `.github/copilot-instructions.md` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `.github/instructions/*.instructions.md` | ✗ | ✓ | ✓ | ✓ | ✓ |
| `AGENTS.md` | ✗ | ✓ | ✓ | ✓ | ✗ |
| `CLAUDE.md` | ✗ | ✓ | ✓ | ✓ | ✗ |
| `~/.copilot/copilot-instructions.md` | ✗ | dotfiles¹ | ✗ | ✓ | ✗² |
| `.github/skills/*/SKILL.md` | — | ✓ | ✓ | ✓ | P |
| `.github/agents/*.agent.md` | — | ✓ | — | ✓ | P |
| `.github/prompts/*.prompt.md` | ✗ | ✗ | ✗ | ✗ | P |

1. Only from a dotfiles repo, and only in cloud-sandbox sessions.
2. JetBrains has its own setting for personal instructions; see the footer.

The code review column means Copilot code review on GitHub.com, which reads files from the PR's head branch.

Sources:
- [GitHub – custom instructions support](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [GitHub – customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet)
- [GitHub – code review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)

## Final layout

```
your-repo/
└── .github/
    ├── copilot-instructions.md
    ├── instructions/
    │   ├── tests.instructions.md
    │   └── frontend.instructions.md
    ├── skills/
    │   └── release-checklist/
    │       ├── SKILL.md
    │       ├── references/versioning.md
    │       └── scripts/bump-version.ps1
    └── agents/
        ├── planner.agent.md
        └── reviewer.agent.md

~/.copilot/
├── copilot-instructions.md
├── skills/<name>/SKILL.md
└── agents/<name>.agent.md

<org>/.github-private/agents/<name>.agent.md   (only if the user owns an org)
```

Docs reading order: [cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet) → [about custom instructions](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions) → [repository instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) → [Anthropic prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) → [about agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) → [skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) → [custom agents configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration).

---

## Footer: manual settings (not files, done by the user)

- **JetBrains personal instructions:** Settings > Tools > GitHub Copilot > Customizations > Global. Paste the same text as `~/.copilot/copilot-instructions.md`.
- **GitHub.com personal instructions:** github.com/copilot > profile picture > Personal instructions. These apply only to Copilot Chat on GitHub.com, and there they take priority over repo and org instructions.
- **Organization instructions** (Copilot Business or Enterprise, org owner only): Org Settings > Copilot > Custom instructions. Use it for short company-wide rules. They apply to GitHub.com Chat, the cloud agent and code review, at the lowest priority.
- **Code review:** custom instructions are on by default. To turn them off: repo Settings > Copilot > Code review > "Use custom instructions when reviewing pull requests".
