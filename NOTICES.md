# Notices

`hirsel.ai/web` is licensed under the repository's MIT License (see `LICENSE`).

This package implements web-layer HTTP primitives from IETF and WHATWG
specifications and adapts selected conformance test vectors from reputable
open-source reference suites:

## RFC 6265 / 6265bis Cookies

- [IETF RFC 6265](https://www.rfc-editor.org/rfc/rfc6265) and
  [RFC 6265bis](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis)
  (cookie parsing, serialization, `__Host-` / `__Secure-` prefixes, `SameSite`,
  and `CookieJar` domain/path/secure/time matching).
- [CHIPS (Cookies Having Independent Partitioned State)](https://developers.google.com/privacy-sandbox/cookies/chips)
  (`Partitioned` attribute).
- [`rwf2/cookie-rs`](https://github.com/rwf2/cookie-rs/tree/4854cbb) (MIT or
  Apache-2.0): cookie attribute, abbreviated-year, variant-date, Max-Age
  saturation, and control-character test vectors in `laws/cookie_laws.hirsel`.
- [Go `net/http`](https://github.com/golang/go/tree/master/src/net/http)
  (BSD-3-Clause): cookie domain/expiry serialization test vectors in
  `laws/cookie_laws.hirsel` and ETag conditional test vectors in
  `laws/etag_laws.hirsel`.
- [Go `net/http/cookiejar`](https://github.com/golang/go/blob/go1.25.5/src/net/http/cookiejar/jar_test.go)
  (go1.25.5, BSD-3-Clause, notice below): `laws/go_jar_rows.hirsel` restates the
  jar tables and lists the cases left out.
- [IETF http-state test suite](https://github.com/abarth/http-state/tree/155e45c6168e6de2eb727193010fd12e3c789185/tests/data/parser):
  the parser cases in `laws/http_state_rows.hirsel` restate each case's
  `Set-Cookie` fields, result URL and expected `Cookie` header. They are an
  IETF Contribution under the IETF Trust Legal Provisions and were also
  distributed under the 3-Clause BSD License as web-platform-tests
  `cookies/http-state`.

```text
Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Google LLC nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## WHATWG Server-Sent Events (SSE)

- [WHATWG HTML Standard §9.2 Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- [web-platform-tests (`eventsource/`)](https://github.com/web-platform-tests/wpt/tree/dcaec93/eventsource)
  (BSD-3-Clause): BOM handling (`format-bom`, `format-bom-2`, `format-bom-split`,
  `format-bom-utf-16`), comment handling (`format-comments`), field parsing
  (`format-field-data`, `format-field-event`, `format-field-event-empty`,
  `format-field-id`, `format-field-id-null`, `format-field-parsing`,
  `format-field-retry-bogus`, `format-field-unknown`, `format-leading-space`,
  `format-newlines`, `format-null-character`, `format-utf-8`) adapted in
  `laws/sse_laws.hirsel`.

```text
Copyright (c) web-platform-tests contributors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Fetch CORS & RFC 9110 / 9111

- [WHATWG Fetch Standard — CORS protocol](https://fetch.spec.whatwg.org/#http-cors-protocol).
- [IETF RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) (§8.8.3 ETag, §13.1.1 If-Match, §13.1.2 If-None-Match).
- [IETF RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) (§5.2 Cache-Control), [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861), and [RFC 8246](https://www.rfc-editor.org/rfc/rfc8246).
