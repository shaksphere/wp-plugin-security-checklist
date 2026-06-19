# wp-plugin-security-checklist

A [Claude Code](https://claude.com/claude-code) **skill**: a practical security
checklist for WordPress plugins that accept user input or render stored content.

## What it covers

- **Authorization & CSRF** — real `permission_callback`s, object-level capability
  checks, nonces for REST/admin/AJAX/public endpoints, `unfiltered_html` gating.
- **Input sanitization** — by type, recursive schema-based sanitization for
  nested data, CSS property/value whitelisting (no `url()`/`expression()`/
  `@import`/script breakouts), JS gating, selector validation.
- **Output escaping** — context-correct escaping at the point of output.
- **Data storage & exposure** — meta REST exposure, `auth_callback`, slashing,
  prepared statements, safe file writes.
- A **quick review grep** cheat-sheet.

## Install

```bash
git clone https://github.com/shaksphere/wp-plugin-security-checklist.git \
  ~/.claude/skills/wp-plugin-security-checklist
```

Claude Code loads skills from `~/.claude/skills/` (user scope) or a project's
`.claude/skills/`. It activates when writing or reviewing WordPress plugin code
that handles REST endpoints, admin saves, post meta, options, custom CSS/JS,
shortcodes, or forms.

## License

MIT. Extracted from building [Open Builder](https://github.com/shaksphere/open-builder)
with Claude Code.
