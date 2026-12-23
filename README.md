# hirsel.ai/web

Pure-Hirsel, **zero-authority** web-layer HTTP primitives for Hirsel applications.

- **Authority:** `[]` (no filesystem, network, clock, or environment grants required).
- **Determinism:** All parsers, serializers, evaluators, and `CookieJar` operations are pure and deterministic; timestamps are passed explicitly.

## Modules

### `cookie` (RFC 6265 / 6265bis + CHIPS)
- `parse_cookie`, `parse_set_cookie`, `parse_set_cookie_owned` — strict control-character and delimiter rejection, case-insensitive attributes (`Expires`, `Max-Age`, `Domain`, `Path`, `Secure`, `HttpOnly`, `SameSite=Strict|Lax|None`, `Partitioned`), RFC 6265 §5.1.1 legacy date parser.
- `validate_prefixes`, `validate_set_cookie`, `validate_cookie` — RFC 6265bis `__Host-` and `__Secure-` prefix rules (matched ASCII case-insensitively) and CHIPS `Partitioned` requiring `Secure`.
- `cookie_writer`, `write_cookie_pair`, `write_set_cookie`, `format_cookie`, `new_cookie` — canonical RFC 6265 / 6265bis serializers with IMF-fixdate formatting and stable attribute ordering.
- `jar`, `jar_store`, `jar_match`, `jar_cookie_header`, `jar_prune`, `jar_len`, `domain_matches`, `path_matches`, `default_path` — pure deterministic RFC 6265 `CookieJar` matching by domain, path, secure transport, and UTC timestamp, ordered longest-path-first then creation order. A single-label `Domain` such as `com` names its own host only; the jar has no public suffix list, so it accepts longer suffixes such as `co.uk`. Hosts are ASCII: convert an international name to its `xn--` form first.

### `sse` (WHATWG Server-Sent Events)
- `decoder`, `feed`, `finish`, `decode_all`, `last_event_id`, `retry_ms` — incremental chunked `text/event-stream` decoder handling CR, LF, and CRLF across arbitrary chunk boundaries, single leading UTF-8 BOM stripping, multi-line `data:`, `event:`, `id:` with NUL rejection, `retry:`, comment lines `:`, U+FFFD UTF-8 replacement, and bounded per-buffer memory limits.
- `buffer`, `event`, `comment`, `retry`, `encode_event`, `as_bytes`, `into_bytes` — deterministic encoder safe against newline injection in data, comments, event names, and IDs.
- `head_defaults` — determines `text/event-stream` media-type match and missing `Cache-Control` / `X-Accel-Buffering` response header defaults.

### `feed` (events that clients follow and resume)
- `open`, `run`, `run_bytes`, `handle`, `publish`, `close` — one task keeps the newest events within `Limits` and numbers them; ids are `<epoch>.<number>`.
- `start_of`, `follow`, `next`, `respond` — stream the feed to a client from its `Last-Event-ID`. A client that reconnects gets the next event, without a gap or a repeat, or a refusal (`Lost`) before the response head.
- A follower holds only its position. A slow client never delays the publisher; when the event it needs has been dropped, its response ends incomplete.

A response that ends normally does **not** mean that the feed is complete. A server that stops, or a stream whose lease ends, closes the body in the same way. Publish a last event that says so, and let clients reconnect until they have seen it:

```hirsel
feed.publish(events, Some("complete"), b"{}")?
feed.close(events, Complete)?
```

After `Complete`, a client that has every event is refused with `Done`: answer 204, which stops a browser's `EventSource` from reconnecting. When the source fails, call `close(events, Failed)`: open responses then end incomplete.

### `cors` (WHATWG Fetch CORS)
- `CorsPolicy`, `OriginPolicy`, `Request`, `Decision`, `RejectReason`, `CorsError`
- `permissive`, `strict`, `validate_policy`, `is_preflight`, `vary_header`, `evaluate` — pure Fetch CORS policy evaluator rejecting `*` wildcard origin or exposed headers when `allow_credentials` is enabled, handling `OPTIONS` preflight and simple/actual CORS requests, echoing requested headers when credentialed `allow_any_header` is set, and emitting proper `Vary` headers.

### `etag` (RFC 9110 §8.8.3 & §13.1)
- `ETag`, `TagList`, `PreconditionOutcome`, `Error`
- `strong`, `weak`, `strong_bytes`, `weak_bytes`, `parse`, `parse_list`, `write`, `format`, `format_bytes` — strict RFC 9110 entity-tag grammar (case-sensitive `W/`, `etagc` including `obs-text`, empty opaque tags).
- `strong_eq`, `weak_eq` — RFC 9110 §8.8.3.2 strong and weak comparison.
- `check_if_match`, `check_if_none_match`, `evaluate_if_match`, `evaluate_if_none_match` — RFC 9110 §13.1.1 / §13.1.2 conditional evaluation supporting `*` and comma-separated lists.

### `cache_control` (RFC 9111 §5.2, RFC 5861, RFC 8246)
- `CacheControl`, `Directive`, `Error`
- `parse`, `parse_directives`, `empty`, `write`, `format` — full directive parser and canonical builder with quoted-string escaping, field-name lists (`private="..."`, `no-cache="..."`), delta-seconds validation/saturation, and extension preservation.
- `no_store_policy`, `immutable_public`, `private_revalidate` — common response cache presets.

## Verification

```bash
hirsel fmt --check .
hirsel check . --locked
hirsel test . --all --locked --rerun --grant Tasks
hirsel audit . --frozen
```
