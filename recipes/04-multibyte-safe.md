# Recipe 04 — Multibyte-safe UTF-8 without mbstring or iconv

## The problem

`mb_strlen`, `mb_substr`, `mb_strpos`, `iconv` — all unavailable. You need to handle German umlauts (ä ö ü ß), French accents, emoji, anything beyond ASCII.

## The workaround

Most multibyte operations have a working equivalent if your input is reliably UTF-8:

```php
// Length in characters (not bytes)
function utf8_length(string $s): int {
    return strlen(utf8_decode($s));  // works for BMP; for full Unicode use preg_match_all('/./u', $s)
}

// Slice by characters
function utf8_substr(string $s, int $start, ?int $length = null): string {
    if ($length === null) {
        return preg_replace('/^.{' . $start . '}/us', '', $s) ?? '';
    }
    return preg_match("/^.{0,$start}(.{0,$length})/us", $s, $m) ? $m[1] : '';
}

// Lowercase ASCII + German umlauts (most common B2B case)
function utf8_strtolower_de(string $s): string {
    return strtr(strtolower($s), [
        'Ä' => 'ä', 'Ö' => 'ö', 'Ü' => 'ü',
    ]);
}

// Strip diacritics (German: replace ä→ae, ö→oe, ü→ue, ß→ss)
function de_ascii(string $s): string {
    return strtr($s, [
        'ä' => 'ae', 'ö' => 'oe', 'ü' => 'ue', 'ß' => 'ss',
        'Ä' => 'Ae', 'Ö' => 'Oe', 'Ü' => 'Ue',
    ]);
}
```

For full Unicode support (emoji, CJK, etc.) install [`symfony/polyfill-mbstring`](https://github.com/symfony/polyfill-mbstring) via Composer — it's pure PHP and works without the mbstring extension.

## Trade-offs

- Regex `/u` flag is slower than native `mb_*`
- `utf8_decode` is deprecated in PHP 8.2+ (still works, but emits warning)
- Locale-sensitive `mb_convert_case` has no clean replacement

## Real-world example

Used everywhere on netzhandwerker.de for German content. The `de_ascii()` function is the canonical slug generator.
