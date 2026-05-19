# Recipe 05 — Crypto basics with hash_hmac and random_bytes

## The problem

`sodium_*`, `gmp_*`, sometimes even `openssl_encrypt` are gone. You still need to sign tokens, hash passwords, and generate secrets.

## The workaround

The core PHP crypto primitives that are virtually always available:

| Need | Function |
|---|---|
| Random bytes | `random_bytes(32)` |
| Random integer | `random_int(0, 999999)` |
| HMAC signature | `hash_hmac('sha256', $data, $secret)` |
| Hash arbitrary data | `hash('sha256', $data)` |
| Hash a file | `hash_file('sha256', $path)` |
| Constant-time compare | `hash_equals($expected, $actual)` |
| Password hash | `password_hash($pw, PASSWORD_BCRYPT)` |
| Password verify | `password_verify($pw, $hash)` |

Practical patterns:

```php
// Signed API token
function api_token(string $user_id, string $secret): string {
    $payload = $user_id . '|' . time();
    $sig = hash_hmac('sha256', $payload, $secret);
    return base64_encode($payload . '|' . $sig);
}

// Generate a random URL-safe ID
function random_id(int $bytes = 16): string {
    return rtrim(strtr(base64_encode(random_bytes($bytes)), '+/', '-_'), '=');
}

// One-time-use token with expiry
function ott_create(string $purpose, int $ttl, string $secret): string {
    $expires = time() + $ttl;
    $payload = "$purpose|$expires|" . random_id(8);
    return $payload . '|' . hash_hmac('sha256', $payload, $secret);
}
```

For symmetric encryption without `openssl_encrypt`, install [`paragonie/halite`](https://github.com/paragonie/halite) via Composer — it's a pure-PHP wrapper that doesn't need the sodium extension if you use the `easy` mode.

## Trade-offs

- HMAC is not encryption — anyone reading the payload can see it, only modification is detected
- `password_hash` with bcrypt is slow (intentional) — limits about 10 logins/sec on a cheap host
- No AEAD without polyfills

## Real-world example

Used in `deploy-gateway.php` for HMAC-signed write operations and in CSRF token generation.
