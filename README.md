# BOBLOX 2.0 — Cloudflare edition

BOBLOX is being rebuilt as a browser-based 3D world creator.

## Current deployment
- Cloudflare Worker: `boblox-platform`
- Public URL: https://boblox-platform.olgakolina71.workers.dev/
- API health: https://boblox-platform.olgakolina71.workers.dev/api/health
- D1 database: `boblox-platform`
- D1 binding: `DB`

## Included in this revision
- New responsive dashboard and world studio
- Eight starter world templates
- 3D scene editing with primitive objects and editable position/color
- Frame-rate-independent basic player movement and jumping
- Cloud account registration/login using PBKDF2 password hashes
- Bearer sessions stored as SHA-256 hashes
- Private/public worlds stored in D1

## Development notes
The deployed Worker serves the HTML app and API from one module. `public/index.html` is the standalone frontend source. `schema.sql` documents the D1 schema. The Worker is deployed through the Cloudflare API; the D1 binding must remain named `DB`.

This is an early 2.0 foundation. Collision with arbitrary objects, full touch gameplay controls, avatar customization, friends, and migration of old localStorage worlds are not yet implemented.
