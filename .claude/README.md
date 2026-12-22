# Session context

Claude runs `.claude/hooks/hook-runner.mjs` at SessionStart and before every tool.
Codex uses the same runner through `.codex/hooks.json`. Review and trust the
native hook definitions before use. These files do not install account hooks.

## Outside contributors

Oyzu's maintainers share private working instructions that you cannot read and do
not need. Work from your fork and the hooks step aside: when `origin` is a GitHub
repository outside `oyzuai`, a session starts normally without them. If you
cloned `oyzuai` directly, set `OYZU_OUTSIDE_CONTRIBUTOR=1` before starting your
client. Your client may also report that it could not install the `oyzu-context`
plugins; ignore that.

## Maintainers

For Codex, the trusted launcher can set `OYZU_CONTEXT_PROJECT_ROOT` to the
absolute checkout root. Otherwise, the hook derives the root with
`git rev-parse --show-toplevel`. A relative or inaccessible root, missing hook
configuration, or runner outside that root fails closed. The runner never walks
up from the tool cwd to search for executable code.

State is stored per client/session in the OS state directory, outside the repo.
Failed context loading invalidates prior success, and a session that has loaded
context once never becomes an outside contributor session. Until context loads, mutations
are denied and only narrow shell reads are allowed. Repair access outside the
unloaded tool session, then retry the trusted SessionStart hook. Runner failures
and timeouts deny with exit 2.

Publication requires a Test-first line and exactly one initiative label. Pushes
allow one literal task-branch refspec. Hooks are guardrails, not a sandbox;
normal review, signing and publication authority still apply.

Run `node --test .claude/hooks/*.test.mjs` and
`bash .claude/test-load-context.sh`. Tests use disposable local fixtures and
remove them on exit.
