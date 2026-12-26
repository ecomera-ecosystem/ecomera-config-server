# AI-assisted development

`AGENTS.md` is this repository's shared guide for Codex and other coding agents. Focused Skills are stored at `.agents/skills/<skill-name>/SKILL.md`; their YAML `name` and `description` support task matching. Contributors may invoke a Skill explicitly when supported by their Codex interface.

Create Skills only for recurring configuration-server workflows. Keep them focused, self-contained, and distinct from repository-wide instructions; validate frontmatter when the Agent Skills validator is available. Update guidance when source precedence, profiles, secret handling, or configuration contracts change. Document only behavior confirmed by this repository and clearly label external runtime assumptions.

Give Codex the affected service/property and acceptance criteria. Have it inspect source precedence before edits, then review the full YAML diff and actual verification results. Commit, push, merge, and deploy require explicit authorization.
