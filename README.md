# Repo Maintainer Agent (TrueForge)

An agent that scans a target repository for concrete, tool-verified issues
(lint / static analysis findings), proposes fixes, **pauses for human
approval**, and — once approved — opens a real pull request with the fix.

Built on [TrueForge](https://github.com/truefoundry/trueforge), TrueFoundry's
open-source agent harness. TrueForge runs the actual agent loop (model calls,
tool routing, approvals, session state); `agent.json` in this repo defines
the agent itself — its model, instructions, and the connectors it's allowed
to use.

## Why this shape

The hackathon brief is explicit about what matters: an agent that can
*reach* real tools, run code *safely*, and be *stopped* before it does
damage. A read-only bug-finder doesn't exercise any of that. This agent
does two things that raise the stakes on purpose:

- It runs real static analysis in a sandbox, not a guess from the model.
- Every write action (branch, commit, PR) is gated behind an explicit
  approval step in `agent.json`'s `approval_required_for` — the agent
  cannot silently push a fix.
- Scanning is delegated to per-language **subagents** (`python-scanner`,
  `js-scanner`) that run in parallel and report findings back to the main
  agent, which merges and prioritizes them before anything is proposed.
  This isn't just for show — a repo with both Python and JS genuinely
  benefits from scanning both at once instead of serially.

## Run it

1. Start TrueForge locally (Node 22+ required):
   ```
   npx @truefoundry/trueforge
   ```
   Opens at `http://localhost:8790`, backed by local SQLite.

2. In the UI: **Settings → Models** → configure a provider (Anthropic/OpenAI)
   with your API key.

3. **Settings → MCP servers** → add the GitHub MCP connector, authenticated
   with a token scoped to the target repository.

4. Import `agent.json` from this repo (or paste its contents) to create the
   agent in the Agents Library.

5. In chat, point it at a repo: *"Scan `<owner>/<repo>` and report any lint
   or static-analysis issues you can back up with tool output."* Review its
   findings, approve the fixes you want applied, and it opens the PR.

## Qodo Code Review Evidence

<!--
Fill in once your PR has gone through Qodo's review:
- Link to the PR
- Screenshot or excerpt of the /agentic_review findings
- What was flagged and what was fixed (fix commits, thread replies, Qodo
  Fix Summary)
- Link to the follow-up review confirming the findings were resolved
-->

- **PR:** _link here_
- **Findings:** _summary of what Qodo flagged_
- **Resolution:** _what was fixed, and the commit(s) that fixed it_
- **Final review status:** _clean / outstanding items and why_
