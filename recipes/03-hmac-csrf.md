# Recipe 03 — Session-less CSRF protection with HMAC tokens

## The problem

`session_start()` is disabled or unreliable on your host. You still need to protect forms against CSRF.

## The workaround

Generate a token that's a HMAC of `(timestamp + IP + form_id)` signed with a server-side secret. Verify it on submit. No state needs to be stored.

```php
const CSRF_SECRET = '32-byte-random-secret-stored-in-config-file';
const CSRF_LIFETIME = 3600;  // 1 hour

function csrf_token(string $form_id): string {
    $payload = sprintf('%d|%s|%s', time(), $_SERVER['REMOTE_ADDR'] ?? '', $form_id);
    $sig = hash_hmac('sha256', $payload, CSRF_SECRET);
    return base64_encode($payload . '|' . $sig);
}

function csrf_verify(string $token, string $form_id): bool {
    $decoded = base64_decode($token, true);
    if ($decoded === false) return false;
    $parts = explode('|', $decoded);
    if (count($parts) !== 4) return false;
    [$ts, $ip, $fid, $sig] = $parts;
    if ((int)$ts + CSRF_LIFETIME < time()) return false;
    if ($fid !== $form_id) return false;
    if ($ip !== ($_SERVER['REMOTE_ADDR'] ?? '')) return false;
    $expected = hash_hmac('sha256', "$ts|$ip|$fid", CSRF_SECRET);
    return hash_equals($expected, $sig);
}
```

Usage in template:

```php
<form method="POST" action="/submit">
    <input type="hidden" name="_csrf" value="<?= htmlspecialchars(csrf_token('contact_form')) ?>">
    ...
</form>
```

On submit:

```php
if (!csrf_verify($_POST['_csrf'] ?? '', 'contact_form')) {
    http_response_code(403);
    exit('CSRF verification failed');
}
```

## Trade-offs

- IP-bound tokens break for users on mobile networks switching cells (relax to /24 if needed)
- Tokens are stateless but visible in HTML source — same as session cookies
- Lifetime fixed in code, not extendable per-request like sessions

## Real-world example

Used on `netzhandwerker.de/kontakt` since session support is unreliable on All-Inkl shared.
