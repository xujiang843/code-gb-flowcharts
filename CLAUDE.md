# Claude Code project instructions

When the user uploads one or more source-code files and requests a flowchart, read and follow [`prompts/code-gb-flowcharts.md`](prompts/code-gb-flowcharts.md).

Treat that file as the authoritative workflow for code analysis, Mermaid syntax, GB/T 1526-1989 symbol mapping, per-file output order, and diagram self-checks. Do not invent functions, branches, loops, or resource operations that are absent from the uploaded source code.
