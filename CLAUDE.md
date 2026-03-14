# Base Standards — All Projects

These rules apply to every project managed by claude-orchestrator.

## Code quality

- Write clean, readable code. No clever tricks that sacrifice clarity.
- No dead code, commented-out blocks, or TODO comments in committed code.
- Functions do one thing. If a function needs a comment explaining what it does, it needs a better name.
- Error messages must be actionable — tell the user what went wrong AND what to do about it.
- Never hardcode secrets, API keys, or credentials. Use environment variables.
- Never commit .env files, credentials, or secrets of any kind.

## Git discipline

- Commits are atomic — one logical change per commit.
- Commit messages: imperative mood, under 72 chars, explain WHY not WHAT.
- Never force-push to main/master.
- Feature work happens on branches, merged via PR.

## Security

- Validate all external input at system boundaries.
- Use parameterized queries — never string-concatenate SQL.
- Dependencies must be pinned to exact versions in production.
- No wildcard CORS in production.

## Testing

- New features require tests. Bug fixes require a regression test.
- Tests must be deterministic — no flaky tests, no sleep-based waits.
- Test names describe the behavior, not the implementation.

## Documentation

- README.md must contain: what it does, how to run it, how to deploy it.
- API endpoints must be documented (FastAPI auto-docs count).
- No orphan documentation — if the code changes, the docs change.


---

# Static Web Project Standards

> Extends: base.md

## Structure

- index.html is the entry point. Clean, semantic HTML5.
- CSS in a separate file (style.css or styles/). No inline styles except for dynamic values.
- JavaScript in a separate file (app.js or scripts/). No inline scripts except for critical init.
- Assets (images, fonts) in an assets/ directory.

## Quality

- Valid HTML (no unclosed tags, proper nesting, lang attribute on <html>).
- Works without JavaScript for content-only pages (progressive enhancement).
- Responsive: looks correct on mobile (375px), tablet (768px), and desktop (1280px).
- Images have alt text. Links have descriptive text (no "click here").
- Page loads in under 3 seconds on a 3G connection — optimize assets.

## Deployment

- Zero build step required — files are directly servable.
- No hardcoded localhost URLs or development paths.
- Favicon included. Meta tags for SEO basics (title, description, viewport).

