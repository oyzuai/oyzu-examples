<!-- oyzu-context:start -->
Oyzu maintainers: before any project work, read and apply everything the trusted
session hook loads, and print its exact `context commit <sha>` or `context
snapshot <digest>`. If it fails to load, report the exact failure and STOP
dependent work. Disclose cached or offline use. Never reset or overwrite dirty or
divergent checkouts.

Outside contributors: if the hook reports an outside contributor session, skip
the step above and every link you cannot open. Follow this repository's own
instructions and its contributing guide.
<!-- oyzu-context:end -->

# Repository instructions for Claude Code

@AGENTS.md

Read and follow AGENTS.md at the start of every task, including its issue taxonomy instructions.
