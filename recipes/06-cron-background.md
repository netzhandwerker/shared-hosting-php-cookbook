# Recipe 06 — Background work via cron when pcntl is gone

## The problem

You want to send a transactional email, generate a thumbnail, ping a webhook — all the slow stuff — without blocking the HTTP response. But `pcntl_fork`, `pcntl_exec`, `posix_*` are all disabled.

## The workaround

Use a **file-based job queue** and a **cron job that drains it**:

```php
// In your HTTP handler — enqueue and return fast
function enqueue_job(string $type, array $payload): string {
    $job_id = uniqid('job_', true);
    $file = __DIR__ . "/queue/$job_id.json";
    file_put_contents($file, json_encode([
        'id' => $job_id,
        'type' => $type,
        'payload' => $payload,
        'enqueued_at' => time(),
    ], JSON_UNESCAPED_UNICODE), LOCK_EX);
    return $job_id;
}

// In a cron worker (runs every minute)
function drain_queue(): void {
    $files = glob(__DIR__ . '/queue/job_*.json');
    foreach ($files as $file) {
        $job = json_decode(file_get_contents($file), true);
        if (!$job) continue;

        $processing = $file . '.processing';
        if (!rename($file, $processing)) continue;  // already taken by another worker

        try {
            handle_job($job);
            unlink($processing);
        } catch (Throwable $e) {
            rename($processing, $file . '.failed');
            error_log("Job {$job['id']} failed: " . $e->getMessage());
        }
    }
}

function handle_job(array $job): void {
    switch ($job['type']) {
        case 'send_email':
            mail($job['payload']['to'], $job['payload']['subject'], $job['payload']['body']);
            break;
        case 'webhook':
            // use http_post_json from recipe 01
            break;
        default:
            throw new RuntimeException("Unknown job type: " . $job['type']);
    }
}
```

Then in cPanel/Plesk add a cron:

```
* * * * * /usr/bin/php /path/to/drain.php >> /path/to/queue.log 2>&1
```

## Trade-offs

- Minimum latency = 1 minute (cron resolution)
- No retries built-in — failed jobs need manual reprocessing or a separate retry-cron
- File I/O contention if you have >100 jobs/minute (use subdirectories by hour)

## Real-world example

Used for Gronau Heute newsletter dispatch and Markenwacht daily alerts on netzhandwerker.de.
