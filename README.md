# ration

**Decompression under a size cap — the "zip bomb" proven stopped both ways in CI.**

A decompression bomb is a tiny compressed payload that expands to a huge amount
of data: a few KB of zeros becomes tens of megabytes (or gigabytes). Decompress
it without a bound and one small request exhausts memory or disk — a denial of
service. `ration` decompresses incrementally and stops the instant the output
would exceed a budget. It shows the bomb **expanding unbounded** with a naive
inflate, then shows the bounded inflate refusing it — on every push.

```
inflate_unsafe(20 KB bomb)             ─► 20 MB materialised (ratio ~1000x)  → BOMB (the risk)
inflate_safe(  20 KB bomb, cap=1 MB)   ─► TooLarge at the cap                 → STOPPED
inflate_safe(  benign data, cap=1 MB)  ─► decompresses correctly              → OK
inflate_safe(  output == cap)           ─► allowed                             → OK
inflate_safe(  output == cap + 1 byte) ─► TooLarge                            → STOPPED
```

## How it works

[`ration.py`](ration.py):

- **`inflate_safe(data, max_bytes)`** — uses a `zlib.decompressobj` and
  decompresses at most `_CHUNK` bytes at a time via the `max_length` argument,
  checking the running output size after each chunk. It raises `TooLarge` as
  soon as the cap is passed, so the full bomb is never materialised in memory.
- **`inflate_unsafe`** — `zlib.decompress` with no bound, included only to
  demonstrate the bomb in the tests.

Bounding the *output* (not trusting the declared or input size) is the control:
the compressed size tells you nothing about what it expands to.

## Run it

Requires Docker.

```bash
bash tests/run_zipbomb.sh
```

Expected tail:

```
 ration decompression bomb: 6 passed, 0 failed
```

## Layout

```
ration.py            inflate_safe (bounded) + inflate_unsafe (the demo)
tests/test_ration.py the two-way proof (bomb expands unbounded, then stopped at the cap; benign round-trips)
tests/run_zipbomb.sh runs it in a pinned Python image
.github/workflows/   CI: the decompression-bomb proof + shellcheck
```

## Limits (what this does and does not prove)

- **Cap the output, and also the ratio and the time.** A size cap stops the
  classic bomb; for streaming consumers also watch the compression *ratio* and
  wall-clock, and cap the number of entries/files for archive formats.
- **Nested and multi-layer bombs need per-layer caps.** A zip-within-zip or
  gzip-within-gzip must be bounded at *each* decompression, not just the outer
  one; apply `inflate_safe` at every layer.
- **This is raw zlib/DEFLATE.** gzip, zip, brotli and zstd each have their own
  APIs and some expose a decompressed-size hint — never trust that hint, enforce
  your own cap. The principle is identical.
- **`inflate_unsafe` is a teaching device** that must never ship for untrusted
  input.

## License

MIT — see [LICENSE](LICENSE).
