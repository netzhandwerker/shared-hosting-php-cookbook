# Recipe 10 — File-based queues without database

## The problem

You need a job queue but the host has no SQLite write access and no Redis. MySQL works but writing rows feels heavy for transient jobs.

## The workaround

Use the filesystem as a queue. One file per job, atomic rename for state transitions.

```
queue/
├── pending/
│   ├── job_abc123.json
│   └── job_def456.json
├── processing/
│   └── job_xyz789.json     (claimed by a worker, locked)
├── done/
│   └── job_old001.json
└── failed/
    └── job_broken.json
```

```php
function enqueue(string $type, array $payload, string $queue_dir = __DIR__ . '/queue'): string {
    $id = 'job_' . bin2hex(random_bytes(8));
    $path = "$queue_dir/pending/$id.json";
    if (!is_dir(dirname($path))) mkdir(dirname($path), 0755, true);
    file_put_contents($path, json_encode([
        'id' => $id,
        'type' => $type,
        'payload' => $payload,
        'enqueued_at' => time(),
    ]), LOCK_EX);
    return $id;
}

function claim_next(string $queue_dir = __DIR__ . '/queue'): ?array {
    $pending = glob("$queue_dir/pending/job_*.json");
    foreach ($pending as $file) {
        $name = basename($file);
        $target = "$queue_dir/processing/$name";
        if (@rename($file, $target)) {
            return json_decode(file_get_contents($target), true);
        }
    }
    return null;  // nothing to do
}

function finish_job(string $id, bool $success, string $queue_dir = __DIR__ . '/queue'): void {
    $from = "$queue_dir/processing/$id.json";
    $to = $success
        ? "$queue_dir/done/$id.json"
        : "$queue_dir/failed/$id.json";
    rename($from, $to);
}
```

Worker loop (run via cron every minute):

```php
$start = time();
while (time() - $start < 50) {  // don't run longer than the cron interval
    $job = claim_next();
    if (!$job) break;
    try {
        process($job);
        finish_job($job['id'], true);
    } catch (Throwable $e) {
        error_log("Job {$job['id']}: " . $e->getMessage());
        finish_job($job['id'], false);
    }
}
```

## Trade-offs

- Glob scanning is slow when `pending/` has 10k+ files — partition by hour or day
- No priorities — jobs are processed in filesystem order (usually insertion order)
- `rename()` across filesystem boundaries fails — keep all subdirs on the same mount
- Worker crashes leave jobs stuck in `processing/` — add a sweeper for stale jobs >10 min

## Real-world example

Used for Gronau Heute newsletter dispatch — 600 subscribers, jobs split into 30-recipient batches, processed nightly.
