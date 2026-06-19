---
name: wp-plugin-security-checklist
description: Security checklist for WordPress plugins that accept user input or render stored content — nonce-guarded REST and admin posts, capability checks, recursive sanitization of nested data against a schema, CSS property/value whitelisting (no url()/expression()/script vectors), capability-gated custom CSS/JS, and escape-on-output. Use when writing or reviewing WordPress plugin code that handles REST endpoints, admin form saves, post meta, options, custom CSS/JS, shortcodes, or front-end forms.
---

# WordPress plugin security checklist

Apply on every path that **accepts input** or **renders stored content**. The
rule of thumb: **sanitize on input, escape on output, authorize every write.**

## Authorization & CSRF

- [ ] Every state-changing **REST route** has a real `permission_callback` —
  never `__return_true` for authenticated actions. Check the *specific* object:
  `current_user_can('edit_post', $post_id)`, not just `is_user_logged_in()`.
- [ ] REST writes rely on the cookie nonce (`X-WP-Nonce` / `wp_create_nonce('wp_rest')`).
- [ ] **Admin form** saves verify a nonce (`check_admin_referer()` /
  `wp_verify_nonce()`) **and** a capability, and bail on `DOING_AUTOSAVE`.
- [ ] `admin-post.php` and AJAX handlers check both nonce and capability.
- [ ] Public endpoints (e.g. form submit) are guarded by a **per-instance nonce**
  and treat all input as hostile.
- [ ] Gate privileged features by capability: `manage_options` for site-wide
  settings, `unfiltered_html` before storing/emitting any custom JS.

## Input sanitization

- [ ] Sanitize by **type**: `sanitize_text_field`, `sanitize_textarea_field`,
  `absint`, `sanitize_key`, `esc_url_raw`, `sanitize_html_class`,
  `wp_kses_post` for rich text (never trust raw HTML).
- [ ] For **nested/tree data**, sanitize **recursively against a schema** with a
  depth guard; drop unknown keys and unregistered types rather than passing them
  through.
- [ ] **CSS values**: whitelist properties and validate values. Reject `url()`,
  `expression()`, `@import`, `behavior`, `javascript:` and `</style`/`</script`
  breakouts. If you must allow a background image URL, emit it through a single
  controlled, `esc_url`-ed `url()` path — not the general CSS sanitizer.
- [ ] **Custom JS** (if supported at all) only stored/emitted for users with
  `unfiltered_html`; neutralize `</script` and cap length.
- [ ] Validate selectors/identifiers used by JS (`querySelector`) against a tight
  character whitelist and a length cap.

## Output escaping

- [ ] Escape at the point of output, by context: `esc_html`, `esc_attr`,
  `esc_url`, `esc_textarea`, `wp_kses_post`. Re-escape even values you sanitized
  on input.
- [ ] Build attributes with `esc_attr` per value; never interpolate raw user
  data into HTML/JS/CSS.
- [ ] Comment any deliberately-unescaped echo with *why* it's trusted (e.g.
  "compiled from sanitized values only by the trusted renderer").

## Data storage & exposure

- [ ] Don't auto-expose sensitive meta in REST (`show_in_rest => false`) and set
  an `auth_callback` on `register_post_meta`.
- [ ] `wp_slash()` data passed to `update_post_meta`/`wp_update_post` (they
  `wp_unslash` internally).
- [ ] Use `$wpdb->prepare()` for every dynamic query; never concatenate input.

## SQL & files

- [ ] No string-concatenated SQL; always prepared statements.
- [ ] File writes stay inside `wp_upload_dir()`, check `wp_is_writable`, write to
  a temp file then `rename`, and degrade gracefully if not writable.
- [ ] Ship an `index.php` silence stub in every plugin directory; `defined('ABSPATH') || exit;` at the top of every PHP file.

## Quick review grep

```bash
grep -rn "__return_true" .            # permission callbacks to audit
grep -rn "\$_POST\|\$_GET\|\$_REQUEST" .   # raw superglobals -> must be sanitized
grep -rn "echo .*\$" .                # echoes to check for escaping
grep -rn "query(\|->query\|\$wpdb" .  # SQL -> must use prepare()
```

Reference implementation: [Open Builder](https://github.com/shaksphere/open-builder)
(`includes/class-security.php`, `class-rest.php`).
