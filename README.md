# Marinade Announcements

Official announcements from the Marinade team — partnerships, product updates, integrations, and ecosystem news.

## Adding an Announcement

Create a new `.md` file in the `/signals` directory:

```
/signals/YYYY-MM-DD-slug.md
```

### Frontmatter Format

```yaml
---
title: "Partnership with Jupiter"
date: 2026-03-04
category: partnership  # product | partnership | integration | ecosystem
assets: [SOL, mSOL]    # optional: related tokens/assets
links:                 # optional: related URLs
  - https://twitter.com/MarinadeFinance/status/...
  - https://medium.com/marinade/...
---
```

### Body

Write the announcement in markdown. Keep it concise — this feeds into Attena's signal aggregator.

## Categories

| Category | Use for |
|----------|---------|
| `product` | New features, launches, updates |
| `partnership` | Strategic partnerships, collaborations |
| `integration` | Protocol integrations, listings |
| `ecosystem` | Grants, community, governance |

## Example

See [`signals/_example.md`](signals/_example.md) for a complete example.
