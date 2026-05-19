# Recipe 07 — Safe path handling and the realpath traps

## The problem

You accept a path from user input (e.g., `?file=docs/readme.md`). You want to make sure they can't escape your jail with `../../../etc/passwd`.

## The workaround

Two-step verification: string check + `realpath()` check.

```php
function safe_path(string $base_dir, string $user_path): string {
    // 1. Reject obvious escape attempts in the raw input
    if (str_contains($user_path, '..') || str_contains($user_path, "\0")) {
        throw new InvalidArgumentException('Path traversal blocked');
    }

    // 2. Reject absolute paths
    if (str_starts_with($user_path, '/') || preg_match('#^[a-z]:#i', $user_path)) {
        throw new InvalidArgumentException('Absolute path not allowed');
    }

    // 3. Join and resolve
    $candidate = rtrim($base_dir, '/') . '/' . ltrim($user_path, '/');
    $real_base = realpath($base_dir);
    $real_candidate = realpath($candidate);

    // 4. If the path doesn't exist yet (write operation), check the parent dir
    if ($real_candidate === false) {
        $parent = dirname($candidate);
        $real_parent = realpath($parent);
        if ($real_parent === false || !str_starts_with($real_parent . '/', $real_base . '/')) {
            throw new InvalidArgumentException('Path escapes jail');
        }
        return $candidate;  // safe to write here
    }

    // 5. For reads/existing files: verify the resolved path is inside the jail
    if (!str_starts_with($real_candidate . '/', $real_base . '/')) {
        throw new InvalidArgumentException('Path escapes jail');
    }
    return $real_candidate;
}
```

## The trap

`realpath()` returns `false` for non-existent paths. If you're checking a path before writing, the check fails because the file doesn't exist yet. You need to verify the **parent directory** instead — that's what step 4 does.

Another trap: `realpath()` resolves symlinks. If your jail directory contains a symlink pointing outside, an attacker who can create files inside can escape. Mitigation: `realpath()` your base dir at server start and store the result; never `realpath()` it again from user input.

## Trade-offs

- `realpath()` does a `stat()` syscall — slow if called in a tight loop
- Behavior differs between OSes for trailing slashes — always normalize
- Doesn't catch race conditions if files are created/deleted between check and use

## Real-world example

The `deploy-gateway.php` jail uses exactly this pattern, hardened with a `.phar` extension blocker and a configurable skip-list.
