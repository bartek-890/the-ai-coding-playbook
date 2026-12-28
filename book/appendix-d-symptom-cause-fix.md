# Symptom → cause → fix

_Appendix D_

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Claude ignores a `CLAUDE.md` rule | File too long; the rule is lost in noise | Prune to under 200 lines; convert enforceable rules to hooks → Ch. [10](10-claude-md.md), [14](14-hooks.md) |
| A rule works, then stops mid-session | It was in a `paths:` rule or nested file and compaction dropped it | Move it to project-root `CLAUDE.md` → Ch. [03](03-the-context-window.md) |
| `CLAUDE.md` doesn’t seem to load | Wrong location, or excluded | `/context` → check **Memory files**; then `claudeMdExcludes` |
| Claude asks about something the file answers | Ambiguous phrasing, not length | Make it concrete and verifiable: “use 2-space indentation”, not “format properly” |
| It saved a rule to memory, then broke it | Your prompt contradicted it — measured 0/3 for auto memory **and** for `CLAUDE.md` | Prose cannot win an argument. Move it to a hook or a `deny` rule → Ch. [11](11-rules-imports-and-auto-memory.md), [14](14-hooks.md) |
| Recent memories stopped taking effect | `MEMORY.md` is past 200 lines or 25 KB; the tail is dropped on load | Open `/memory`, prune stale entries; move detail into topic files → Ch. [11](11-rules-imports-and-auto-memory.md) |
| A subagent doesn’t know what the session remembered | Subagents do not inherit the main conversation’s auto memory | Restate it in the delegation prompt, or give the agent its own `memory` field → Ch. [11](11-rules-imports-and-auto-memory.md), [13](13-subagents.md) |
| Agent forgets earlier instructions | Window bloat plus lost-in-the-middle | `/clear`, delegate reads to subagents → Ch. [03](03-the-context-window.md) |
| Rules held early, broken by turn 30 | The constraint is still in the transcript but no longer near either edge | Move it into a file that gets re-injected; restate it in the turn that matters → Ch. [03](03-the-context-window.md) |
| Mid-feature, it acts like a brand-new agent | Auto-compaction summarised the working context away | `SessionStart` hook with `source: "compact"` re-injects; keep the spec in a file → Ch. [03](03-the-context-window.md), [14](14-hooks.md) |
| A clean diff against code that doesn’t exist | A fabricated path or function became context for later turns | Make it quote the code before changing it; `@`-mention the real file; close with a command that fails loudly → Ch. [03](03-the-context-window.md) |
| Sessions compact much earlier than they used to | Since v2.1.334 the default auto-compact window is 400K, so it runs at about 367K | `/autocompact 1M` restores about 967K, saved per model version → Ch. [03](03-the-context-window.md) |
| Session slows down and quality drops | Every turn replays the whole history | `/context`, then `/compact` with instructions |
| A long-idle conversation “forgot” details when you came back | Idle compaction summarised it before the one-hour cache expired (200K+ tokens, idle about an hour) | Keep must-survive rules in project-root `CLAUDE.md`; `"idleCompaction": false` or the `/config` row turns it off → Ch. [03](03-the-context-window.md) |
| A skill never triggers | Description doesn’t name the trigger | Add `when_to_use` with phrases you actually type → Ch. [12](12-skills.md) |
| A skill triggers constantly | Description too broad | Narrow it, or `disable-model-invocation: true` |
| Skill A can’t invoke skill B | B has `disable-model-invocation: true` — a hard gate | Remove the flag on B; there is no override |
| Subagent ignores a project rule | It’s `Explore` or `Plan` — they skip `CLAUDE.md` by design | Restate the rule in the delegation prompt → Ch. [13](13-subagents.md) |
| `/rewind` didn’t restore something | Bash-made change, subagent edit, or a symlinked path | `git revert`. Commit before delegating. → Ch. [26](26-recovery.md) |
| `/goal` never completes | The proof isn’t in the transcript — the evaluator can’t run tools | Name the command in the condition; make Claude run it each turn → Ch. [22](22-the-unattended-run.md) |
| `/goal` won’t start | Workspace not trusted, or hooks disabled | Accept the trust dialog; check `disableAllHooks` / `allowManagedHooksOnly` |
| Auto mode keeps prompting | Classifier blocked 3 in a row or 20 total | Approve once to resume; configure trusted infrastructure → Ch. [05](05-permission-modes-and-the-sandbox-ladder.md) |
| `claude -p` or CI denies every tool call | `-p` starts in Manual since v2.1.302; nothing pre-approves the call | `--allowedTools`, or `--permission-mode auto` / `dontAsk` → Ch. [09](09-the-cli.md) |
| `claude -p` exits 0 but nothing happened | A command was refused, such as `mv` in `acceptEdits` or `xargs rm`; a refusal is not an error | Check the result itself, read `permission_denials`, add the missing allow rule → Ch. [09](09-the-cli.md) |
| An allow rule doesn’t stop the prompt | A broader `ask` rule also matches, and ask is checked before allow | Narrow or remove the ask rule → Ch. [05](05-permission-modes-and-the-sandbox-ladder.md) |
| Your user `CLAUDE.md` stopped loading | `CLAUDE_CONFIG_DIR` is set; since v2.1.347 that turns `~/.claude` instructions off | Import `@~/.claude/CLAUDE.md` from that folder’s `CLAUDE.md` → Ch. [10](10-claude-md.md) |
| A session starts in auto mode, or `defaultMode: "auto"` is ignored | Auto is the built-in start since v2.1.284; `auto` and `bypassPermissions` are ignored in project settings; an unsupported model starts Manual | Set `permissions.defaultMode` in `~/.claude/settings.json`; managed `disableAutoMode: "disable"` removes auto → Ch. [05](05-permission-modes-and-the-sandbox-ladder.md) |
| A boundary you stated got ignored | Compaction removed the message that stated it | Use a `permissions.deny` rule instead |
| A `prompt` hook never fires, and logs nothing | `"model"` is a bare alias — `"haiku"`, `"sonnet"`, `"opus"` | Omit the field, or give the full model ID → Ch. [14](14-hooks.md) |
| A Stop hook passes on a turn where nothing ran | The check greps the command name, which also appears in the instruction not to run it | Match on evidence instead: an exit status of 0, or a test summary line → Ch. [14](14-hooks.md) |
| An unattended agent did something you cannot undo | The classification lived in a prompt, where every turn re-weighs it | `deny` for doors nobody opens unattended, `ask` for the rest; keep production credentials out of the environment → Ch. [05](05-permission-modes-and-the-sandbox-ladder.md), [22](22-the-unattended-run.md) |
| Sandboxed Claude still read a credential | The built-in list (v2.1.341+) covers sandboxed Bash only, and leaves out `~/.npmrc`, `~/.kube`, and environment variables. Some Claude Desktop sessions don’t apply it | `sandbox.credentials` **and** `permissions.deny` — both layers → Ch. [05](05-permission-modes-and-the-sandbox-ladder.md) |
| A sandboxed command can no longer read a key it needs | That same list hides `~/.ssh`, `~/.aws`, and others | Return the one path with `sandbox.filesystem.allowRead` → Ch. [05](05-permission-modes-and-the-sandbox-ladder.md) |
| Deny rule bypassed by a script | Rules cover recognised file commands, not arbitrary subprocesses | OS-level sandbox → Ch. [05](05-permission-modes-and-the-sandbox-ladder.md) |
| Edit fails: “old_string not found” | Whitespace mismatch, or the file changed on disk | Re-read the file; ask for a wider unique anchor |
| Grep misses files Glob finds | Grep respects `.gitignore`; Glob does not | Pass the path directly. On macOS, Linux, and WSL both tools are absent by default — Claude searches through Bash → Ch. [04](04-tools-and-the-permission-split.md) |
| WebFetch says a page “doesn’t mention” X | The extraction prompt didn’t ask; Claude never saw the page | Re-fetch with a prompt that asks for X specifically |
| Startup feels heavy | MCP names, skill descriptions, agent roster | `/context`; disconnect unused servers → Ch. [02](02-the-startup-tax.md) |
| Costs rose after you trimmed tokens | The trim broke cache hits worth more than the tokens | Mask or drop turns; never rewrite cached text → Ch. [29](29-the-cost-levers.md) |
| Costs rose and sessions “feel worse” | A broken cache looks exactly like a worse model from outside | Check `cache_read_input_tokens` and what started rewriting your prefix → Ch. [29](29-the-cost-levers.md) |
| `/code-review` stopped reporting cleanups | Since v2.1.328 it reports bugs and `CLAUDE.md` violations only, on most models | `/simplify` for reuse, simplification, and efficiency → Ch. [08](08-slash-commands-the-complete-map.md) |
| Fast mode errors on Opus 4.8 | Fast mode for Opus 4.8 was removed on 2026-11-30, with no fallback | `/model` to Opus 5.5, or `/fast off` → Ch. [28](28-effort-thinking-and-fast-mode.md) |
| Fast mode is on, but Opus 5.6 is no faster | On the Anthropic API Opus 5.6 has no fast mode; it runs at standard speed while `/fast` shows ON | `/model claude-opus-5-5` for speed, or `/fast off` → Ch. [28](28-effort-thinking-and-fast-mode.md) |
| API returns 400: “bound to a different conversation” | The system prompt, tools, or an earlier message changed before a replayed thinking block | Keep history append-only → Ch. [27](27-model-tiers.md) |
| Opus 5.5 or 5.6 seems shallower than Opus 5 did | It starts at `medium`; an effort level saved before per-model `/effort` does not apply to it | `/effort high` for hard work — Anthropic reports that Opus 5.5 at `medium` roughly matches Opus 5 at `high` on its coding evals → Ch. [28](28-effort-thinking-and-fast-mode.md) |
| A command from a guide says `Unknown command` | Removed, renamed, or gated behind a newer version | `/help` for what your build has; `/changelog` for when it changed → Ch. [08](08-slash-commands-the-complete-map.md) |
| Requests start failing behind a company proxy | The proxy allows only the exact path `/v1/messages`. Claude Code also uses paths under `/v1/messages/`: on Pro, Max, and Ultra with custom TLS settings already, on every paid subscription from 5 January 2027 or later | Allow the prefix `/v1/messages` instead of the exact path |
| Something is broken and you can’t tell why | Your own configuration | `claude --safe-mode`, then `/doctor`, then bisect |

---

[← The ten-file harness](appendix-c-the-ten-file-harness.md) · [Contents](../README.md) · [Glossary →](appendix-e-glossary.md)
