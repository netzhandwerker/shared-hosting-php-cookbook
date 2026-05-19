# Recipe 02 — Replacing shell_exec / exec on locked-down hosts

## The problem

`shell_exec`, `exec`, `passthru`, `system`, `proc_open` — all disabled via `disable_functions` in `php.ini`. Your shell-pipeline scripts have to be rewritten in pure PHP.

## The workaround

Use PHP's built-in equivalents:

| Shell call | PHP replacement |
|---|---|
| `find /path -type f -name "*.md"` | `RecursiveIteratorIterator` over `RecursiveDirectoryIterator` |
| `tar czf out.tar.gz dir/` | `PharData` with `gz` compression |
| `unzip file.zip` | `ZipArchive::extractTo()` |
| `sha256sum file` | `hash_file('sha256', $file)` |
| `du -sh dir/` | sum of `filesize()` from recursive iterator |
| `wc -l file` | `count(file($path))` |
| `grep "needle" file` | `preg_grep` on `file($path)` |
| `mv old new` | `rename($old, $new)` |
| `cp -r src dst` | recursive iterator + `copy()` |

Example — count files recursively:

```php
function count_files(string $dir, string $extension = '.md'): int {
    $count = 0;
    $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($dir, RecursiveDirectoryIterator::SKIP_DOTS));
    foreach ($it as $file) {
        if ($file->isFile() && str_ends_with($file->getFilename(), $extension)) {
            $count++;
        }
    }
    return $count;
}
```

Example — create a tar.gz archive:

```php
function tar_gz_directory(string $source_dir, string $output_path): bool {
    $phar = new PharData($output_path . '.tar');
    $phar->buildFromDirectory($source_dir);
    $phar->compress(Phar::GZ);
    unlink($output_path . '.tar');  // remove uncompressed intermediate
    return file_exists($output_path . '.tar.gz');
}
```

## Trade-offs

- Slower than shell tools for very large file sets (5-10x slower for `find` over 100k files)
- Memory usage higher when collecting results into arrays
- Some operations have no good equivalent (e.g., `rsync`, `parallel`)

## Real-world example

Used in `deploy-gateway.php` for path-jailed directory listing and SHA-256 verification.
