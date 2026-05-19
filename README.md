# shared-hosting-php-cookbook

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![PHP 8+](https://img.shields.io/badge/PHP-8+-blue.svg)](https://php.net)

Workarounds for cheap shared PHP hosting where half the standard library is missing. Real patterns from production servers running on All-Inkl, IONOS, Strato, Hosteurope.

If you've ever seen `Call to undefined function curl_init()` and want to throw your laptop out the window, this cookbook is for you.

## What's typically missing on shared hosting

| Extension / function | Common on cheap shared? | Workaround chapter |
|---|---|---|
| `curl` | ❌ rarely | [HTTPS without curl](recipes/01-http-without-curl.md) |
| `openssl_*` for streams | ❌ often disabled | [HTTPS without curl](recipes/01-http-without-curl.md) |
| `shell_exec`, `exec`, `passthru` | ❌ always disabled | [Replace shell calls](recipes/02-no-shell-exec.md) |
| `session_start` | ❌ sometimes | [HMAC-CSRF tokens](recipes/03-hmac-csrf.md) |
| `mbstring` | ❌ often | [Multibyte-safe UTF-8](recipes/04-multibyte-safe.md) |
| `iconv` | ❌ often | [Multibyte-safe UTF-8](recipes/04-multibyte-safe.md) |
| `filter_var` | ✓ usually | — |
| `Zlib` | ✓ usually | — |
| `bcmath`, `gmp`, `sodium` | ❌ rarely | [Crypto basics with hash_hmac](recipes/05-crypto-basics.md) |
| `pcntl_*` | ❌ never | [Cron-driven background work](recipes/06-cron-background.md) |
| `realpath` | ✓ but tricky | [Safe path handling](recipes/07-safe-paths.md) |

## How to use this cookbook

Each recipe is a standalone Markdown file in [`recipes/`](recipes/) with:

1. **The problem** — what you tried, what error you got
2. **The workaround** — code that works in the absence of the extension
3. **Trade-offs** — what you lose compared to the "proper" solution
4. **Real-world example** — link to where this pattern is in production use

Code blocks are MIT-licensed snippets you can copy verbatim.

## Recipes

- [01 — HTTPS without curl (fsockopen + manual TLS handshake or stream_socket_client)](recipes/01-http-without-curl.md)
- [02 — Replacing shell_exec / exec on locked-down hosts](recipes/02-no-shell-exec.md)
- [03 — Session-less CSRF protection with HMAC tokens](recipes/03-hmac-csrf.md)
- [04 — Multibyte-safe UTF-8 without mbstring or iconv](recipes/04-multibyte-safe.md)
- [05 — Crypto basics with hash_hmac and random_bytes](recipes/05-crypto-basics.md)
- [06 — Background work via cron when pcntl is gone](recipes/06-cron-background.md)
- [07 — Safe path handling and the realpath traps](recipes/07-safe-paths.md)
- [08 — The apostrophe trap in single-quoted strings](recipes/08-apostrophe-trap.md)
- [09 — Rate limiting without Redis](recipes/09-rate-limiting.md)
- [10 — File-based queues without database](recipes/10-file-queues.md)

## Why this exists

I run [Die Netzhandwerker](https://netzhandwerker.de) and several sub-brands on All-Inkl shared hosting. The platform is rock-solid for €5/month but the PHP environment is stripped down: no curl, no openssl streams, no sessions, no exec. After 200+ deploys I've collected the workarounds in this cookbook.

Most of these patterns also work on IONOS, Strato, Hosteurope, and the budget tier of pretty much any European shared hosting provider.

## Companion project

For full deploy automation on these constrained hosts, see [shared-hosting-deploy-kit](https://github.com/netzhandwerker/shared-hosting-deploy-kit) — a single-file PHP gateway that lets you push code, run snapshots, and roll back without SSH.

## Contributing

Got a workaround that saved you a weekend? Open a PR. New recipes follow this template:

```markdown
# Recipe NN — Title

## The problem
...

## The workaround
\`\`\`php
// minimal working code
\`\`\`

## Trade-offs
- What you lose vs. the "proper" solution

## Real-world example
- Link to production use, anonymized if needed
```

## License

Text and explanations: CC BY 4.0 — attribute me when reusing.
Code snippets in `recipes/`: MIT — copy and adapt freely.

## Author

Daniel Wesseling — [Die Netzhandwerker](https://netzhandwerker.de), Gronau (Westfalen), Germany.
