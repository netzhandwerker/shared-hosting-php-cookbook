# Recipe 08 — The apostrophe trap in single-quoted strings

## The problem

You write:

```php
$message = 'Google's algorithm changed';
```

And get:

```
Parse error: syntax error, unexpected identifier "s"
```

Single quotes don't interpolate variables — that's PHP 101. But they also can't contain literal apostrophes without escaping.

## The workaround

Three options, in order of preference:

```php
// Option 1: escape the apostrophe
$message = 'Google\'s algorithm changed';

// Option 2: use double quotes (safe for static text with no $ or \)
$message = "Google's algorithm changed";

// Option 3: heredoc for longer text
$message = <<<TEXT
Google's algorithm changed last week. Here's what to do:
- Check Search Console
- Review canonical tags
TEXT;
```

## Why this matters in production

When you write deployment scripts that bundle PHP code into shell variables (e.g., `--data-urlencode "content=..."`), the apostrophe in a single-quoted PHP string can survive the shell escape and break the resulting PHP file. The error only appears at the first HTTP request — usually with a generic 500 — and is annoying to track down.

Defensive pattern: never use single quotes for content that might contain apostrophes. Use double quotes or heredoc.

```php
// Defensive default
$company_name = "Daniel's Workshop";  // double quotes, safe
$slug = 'daniels-workshop';            // single quotes OK for known-safe content
```

## Detection

Pre-deploy check that catches it:

```bash
grep -nE "'[^']*'[^']*s '" file.php && echo "Suspicious apostrophe pattern found"
```

Or after deploy, hit the page and grep for `Parse error|Fatal error`:

```bash
curl -s https://example.com/page | grep -E 'Parse error|Fatal error' && echo "BROKEN"
```

## Real-world example

Cost me 3 deploys in March 2026 to track down. Now part of the pre-deploy checklist for netzhandwerker.de.
