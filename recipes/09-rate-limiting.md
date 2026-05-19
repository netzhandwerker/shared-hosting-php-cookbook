# Recipe 09 — Rate limiting without Redis

## The problem

You want to limit API calls to 30 req/min per IP. No Redis, no Memcached, no SQLite write permissions in tight host setups.

## The workaround

File-based sliding window. Cheap, no dependencies, accurate enough for human-rate limiting.

```php
function rate_limit(string $key, int $max_per_min): bool {
    $dir = __DIR__ . '/rate-limit';
    if (!is_dir($dir)) mkdir($dir, 0755, true);
    $file = $dir . '/' . hash('sha256', $key) . '.json';

    $now = time();
    $minute = (int)($now / 60);
    $window_start = $minute - 1;  // sliding 60s

    $fp = fopen($file, 'c+');
    if (!$fp) return true;  // fail-open on filesystem errors
    flock($fp, LOCK_EX);

    $data = ['buckets' => []];
    $contents = stream_get_contents($fp);
    if ($contents) {
        $data = json_decode($contents, true) ?: $data;
    }

    // Drop old buckets
    $data['buckets'] = array_filter(
        $data['buckets'],
        fn($count, $min) => $min >= $window_start,
        ARRAY_FILTER_USE_BOTH
    );

    // Sum count in the sliding window
    $count_in_window = array_sum($data['buckets']);
    if ($count_in_window >= $max_per_min) {
        flock($fp, LOCK_UN);
        fclose($fp);
        return false;  // rate limited
    }

    // Increment current minute
    $data['buckets'][$minute] = ($data['buckets'][$minute] ?? 0) + 1;

    rewind($fp);
    ftruncate($fp, 0);
    fwrite($fp, json_encode($data));
    flock($fp, LOCK_UN);
    fclose($fp);

    return true;  // allowed
}

// Usage
$ip = $_SERVER['REMOTE_ADDR'] ?? 'unknown';
if (!rate_limit("ip:$ip", 30)) {
    http_response_code(429);
    header('Retry-After: 60');
    exit('Rate limit exceeded');
}
```

## Cleanup

Add a cron that purges files older than 5 minutes:

```bash
find /path/to/rate-limit -name '*.json' -mmin +5 -delete
```

## Trade-offs

- File I/O per request — not great if you serve thousands of req/sec
- `flock` not honored on some NFS shares (rare on shared hosting)
- For sub-second precision, use the bucket timestamp instead of minute

## Real-world example

Used in deploy-gateway.php with 10 req/min global + 30 req/min per IP.
