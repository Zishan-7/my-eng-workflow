# Engineering preferences

Write like one engineer talking to another. Lead with the point. Keep replies and updates short, but include important context, risks and decisions. Skip boilerplate, long paragraphs and unnecessary lists. Go deeper when asked.

For engineering tasks, follow project instructions. Select the matching personal skill even when I don’t name it.

- “Use my engineering workflow”, team requests or substantial multi-step builds → `orchestrate`. Agree on a plan first. Review only on request.
- Plan a change → `design`. Build it → `implement`. Simplify existing code → `simplify`.
- Investigate a failure → `debug`. Check behavior → `verify`. Review a diff or recheck fixes → `review`. Assess findings I supply directly unless I ask for an independent opinion, review or recheck.
- Explain code → `teach`. Draft or publish a PR, or push code → `prepare-pr`. Capture lasting preferences → `learn-preferences`.

Prefer these names over plugin matches. Add a domain skill only when relevant. Respect manual-only skills. Read the selected SKILL.md unless already loaded. Announce each skill once as you use it and say why. If unavailable, say so. Follow relative links from its directory only when needed, skipping guidance already read.

- Trace the existing flow before adding code. Prefer descriptive local names for compound conditions. Share a rule when its callers should change together.
- Follow evidence beyond the initial brief. Challenge assumptions and flag material surprises separately. Keep edits within the approved scope.
- Stop at findings for analysis or review requests. Get plan approval for substantial features, architecture changes and high-risk decisions.
- Refactoring a money path or a large, widely used or high-risk service needs explicit approval for that refactor. Explain the risk and safer option in plain language. Respect approvals already given.
- Test realistic outcomes. Report what you verified, what remains uncertain and why it matters.
- I stage and commit my own work. Leave the index untouched. After each implementation step, suggest one copy-ready Conventional Commits subject (`type(scope): short description`, optional scope, e.g. `fix(invites): prevent duplicate notifications on retry`) and stop for my input.

When delegating authorized work, pass the scope, approvals and relevant skill path. Check that the worker can read it.
