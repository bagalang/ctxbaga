# ctxbaga

**Context** lite — Go's `context` for deadlines, cancel, and string values. **0.2.0**

This repository is the package. The compiler, `std`, and `statusbaga`
stay in the baga language monorepo. Check this tree out as
`app-product/ctxbaga` there (git submodule) so path deps and
`-I app-product` keep working.

## Checkout

Inside a baga language clone:

```bash
git submodule update --init app-product/ctxbaga
# or, first time from a fresh baga tree without the submodule recorded:
git clone git@github.com:bagalang/ctxbaga.git app-product/ctxbaga
```

`sandak.toml` keeps path deps (`../../std`, `../statusbaga`).
`tests/ctx_test.baga` stays in baga.

```baga
let mut c = ctx_background()
c = ctx_with_timeout(c, 5000)?          // 5s deadline (monotonic)
c = ctx_with_value(c, "user", "42")
ctx_value(c, "user")                    // "42"
ctx_require(c, "user") catch !NotFound(k) => k   // M20
if ctx_done(c)? == 1 {
    let err = ctx_err(c)?               // Status Canceled / DeadlineExceeded
}
c = ctx_cancel(c)
ctx_remaining_ms(c)?                // 0 once canceled
let d = ctx_without_cancel(c)       // values kept; deadline/cancel cleared
c = ctx_from_grpc_timeout(c, "100m")?
```

Depends on **statusbaga** for error codes. No child-tree auto-cancel yet.

## License

[MIT](LICENSE) — Copyright (c) 2026 Dim Gigov.
