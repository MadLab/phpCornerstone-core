# PHP Cornerstone core

Clean URLs for ordinary PHP websites. PHP 8.3+, no runtime dependencies.

This is the **1.0 rewrite under review**, not a published release. It replaces the
old MVC application API. The companion `madlab/phpcornerstone` project is the
website and downloadable starter.

```php
require __DIR__ . '/vendor/autoload.php';
Cornerstone\Site::run(__DIR__, require __DIR__ . '/config.php', require __DIR__ . '/redirects.php');
```

Place pages in `pages/`. `index.php` maps to `/`, `about.php` to `/about`, and
`docs/index.php` to `/docs`. Lowercase `.php` files only. Hidden and underscore
segments are private. Duplicate routes and file symlinks fail explicitly.

Use ordinary PHP includes for shared markup. Every page gets `$site`, whose
`url('/about')` method prefixes the optional `base_path`. `Cornerstone\escape()`
escapes HTML text and quoted attributes with UTF-8 substitution.

Exact redirects run before file mapping. A string destination uses 301; an array
`['to' => '/new', 'status' => 302]` uses a temporary redirect. Incoming query
strings are ignored for matching and dropped from explicit redirect destinations.
Absolute HTTP(S) destinations are supported; protocol-relative URLs and credentials
are rejected. Local redirect cycles are rejected, including cycles via page aliases.
External chains are not fetched or inspected. This is not a regex rewrite engine.

Existing page aliases (`/about/`, `/about.php`, `/docs/index.php`, `/docs/index`)
redirect to the clean path with 308, preserving method and raw query. URL decoding
happens once. Encoded separators, traversal, hidden segments, malformed UTF-8, control
characters, spaces, and double encoding are rejected. Names are case-sensitive.

GET, HEAD, and POST are supported; other methods return 405. HEAD executes the page
without sending a body. Pages may set native headers and status. Avoid `exit`, manual
output-buffer manipulation, or streaming: normal rendering buffers the response.
Missing pages use `errors/404.php` if present and return 404. Uncaught failures return
500, log the exception, and hide details unless `debug` is explicitly enabled.

`public/` must be the only web root. Serve assets separately from there. Configure
HTTPS, accepted hostnames, and proxy trust in the web server. The engine never infers
a hostname from request or forwarded headers. PHP pages and configuration are trusted
code; this is not a sandbox for untrusted authors.

## Development

```sh
php tests/run.php
```

The tests use temporary fixtures and no third-party test runner. The companion
starter also tests the bundled archive through real HTTP requests. CI is configured to run the core
on PHP 8.3, 8.4, and 8.5. File indexing is intentionally simple and rebuilt per request;
this release targets small sites, not application-scale route tables.

Made by [MadLab](https://madlab.com/).
