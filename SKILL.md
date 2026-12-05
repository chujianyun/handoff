---
name: handoff
description: Compact the current conversation into a handoff document for another agent and open the folder containing it.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) - not the current workspace.

Include a "suggested skills" section in the document, naming which skills the next agent should call the Skill tool for.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.

After the document has been saved, resolve its absolute path and open its containing folder in the user's local desktop session. Pass the directory as a single argument. In the commands below, `directory` holds the actual absolute folder path.

- macOS: `open "$directory"`
- Windows (PowerShell): `Invoke-Item -LiteralPath $directory`
- Linux desktop: `xdg-open "$directory"`

Run the opener before replying when the user's desktop and the saved file are accessible from the same environment. If there is no accessible desktop session or the opener fails, say so. Always return the absolute path to the handoff document so the user can open or copy it.
