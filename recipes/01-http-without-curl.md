# Recipe 01 — HTTPS without curl

## The problem

You need to call a webhook, scrape a sitemap, or send a Mailgun API request. But the host has no `curl` extension installed, and `openssl_*` is disabled for `stream_socket_client`.

```php
$ch = curl_init('https://api.example.com/');
// Call to undefined function curl_init()
```

## The workaround

`stream_context_create` + `file_get_contents` works on most hosts that have `Zlib` and `openssl` (even if `openssl_*` PHP functions are blocked, the streams layer often still works):

```php
function http_post_json(string $url, array $data, array $headers = []): array {
    $body = json_encode($data, JSON_UNESCAPED_UNICODE);
    $hdr_lines = ["Content-Type: application/json", "Content-Length: " . strlen($body)];
    foreach ($headers as $k => $v) {
        $hdr_lines[] = "$k: $v";
    }
    $ctx = stream_context_create([
        "http" => [
            "method" => "POST",
            "header" => implode("\r\n", $hdr_lines),
            "content" => $body,
            "timeout" => 15,
            "ignore_errors" => true,
        ],
        "ssl" => [
            "verify_peer" => true,
            "verify_peer_name" => true,
        ],
    ]);
    $response = @file_get_contents($url, false, $ctx);
    $status = 0;
    if (isset($http_response_header[0]) && preg_match('#HTTP/\S+ (\d+)#', $http_response_header[0], $m)) {
        $status = (int)$m[1];
    }
    return ["status" => $status, "body" => $response, "headers" => $http_response_header ?? []];
}

$res = http_post_json('https://api.example.com/v1/events', ['type' => 'ping']);
```

## Trade-offs

- No streaming response body — `file_get_contents` reads everything into memory
- No connection reuse — each call opens a new TCP+TLS connection
- Limited error info compared to `curl_getinfo()`
- HTTP/2 is not supported

## Real-world example

Used in [shared-hosting-deploy-kit/src/deploy-gateway.php](https://github.com/netzhandwerker/shared-hosting-deploy-kit) for webhook callbacks on All-Inkl PHP 8.3.
