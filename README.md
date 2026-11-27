# Render Handoff Technician for Claude Code

Use before a .rendercdf handoff or after render/export dependencies change. Checks software compatibility, relocatability and editable delivery.

## Install

1. Review the [agent definition](.claude/agents/render-handoff-technician.md) and download the [raw Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-render-handoff-technician/main/.claude/agents/render-handoff-technician.md).
2. Save it as `.claude/agents/render-handoff-technician.md` in the project you want to use. For user-wide availability, choose `~/.claude/agents/render-handoff-technician.md` instead. Preserve the filename and YAML header. Compare an existing same-name definition before replacing it.
3. Open Claude Code in the project and check `/agents` for `render-handoff-technician`. If a manually added definition is missing, restart the session and check its location. [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents)

## Try it

> Use render-handoff-technician on this assignment. Using our RenderKit, README and sample job, preflight a relocated copy. Identify missing dependencies and demonstrate an MP4 and a reversible edit in the reopened CapCut project.

Supply the approved brief, versioned source files, shot IDs or frame ranges, and the available references. Specify review only or authorize a scoped, reversible change. Verify the resulting delegation in Claude Code and inspect the returned artifact or evidence.

## What to verify

Handoff includes package/version, test interval, outputs, dependency manifest, real test results, and the next operator action. Never invent the .rendercdf schema or mark a GPU render successful from an environment screenshot.

This Markdown definition relies on the media, software and permissions available in your session. Publication checks cover file contents. Live Claude Code invocation and media production have not been tested for this release.
