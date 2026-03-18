# @rspack/dev-server@1.2.x serves corrupted files when `static` points to the output directory

When using `@rspack/dev-server@1.2.x` with `devServer.static` pointing to the same directory as `output.path` and `devServer.devMiddleware.writeToDisk: true`, the dev server serves corrupted JS files. The beginning of the file is duplicated and inserted partway through the file content, producing invalid JavaScript.

The same configuration works correctly with `webpack-dev-server` (via webpack) and with `@rspack/dev-server@1.1.5`.

## Reproduction

```sh
pnpm install
pnpm dev:rspack
# In another terminal:
diff <(curl -s http://localhost:8080/main.js) rspack-dist/main.js
```

The served file differs from the file on disk. The beginning of the file is duplicated and inserted partway through. The file written to disk by `writeToDisk` is correct.

For comparison, webpack serves the file correctly with the same config:

```sh
pnpm dev:webpack
diff <(curl -s http://localhost:8080/main.js) webpack-dist/main.js
# No output (files are identical)
```

## Root cause

In `@rspack/dev-server@1.2.x` (introduced by [rstackjs/rspack-dev-server#68](https://github.com/rstackjs/rspack-dev-server/pull/68)), when `writeToDisk: true` and `static` points to the output directory, both `webpack-dev-middleware` and `express.static` serve the same file. Two pipes write to the same HTTP response, producing corrupted output.

The underlying mechanism:

1. `webpack-dev-middleware` finds the file via `getFilenameFromUrl()` and opens it with `createReadStream`.
2. It pipes the stream to the response, then listens for the stream's `"ready"` event to call `next()` (continuing the Express middleware chain).
3. The `"ready"` event fires when the file descriptor is opened, **before any data has been written** to the response (`headersSent` is still `false`).
4. `express.static` receives the request, sees `headersSent=false`, finds the same file on disk, and starts its own pipe to the same response.
5. Both pipes write interleaved chunks. Node.js truncates at the `Content-Length` boundary, producing a file whose beginning is duplicated partway through.

### Why webpack-dev-server is not affected

With webpack, the compiler's `outputFileSystem.createReadStream` returns a stream that does **not** emit a `"ready"` event. As a result, the `goNext()` callback in `webpack-dev-middleware` is never invoked, `next()` is never called, and `express.static` never runs. The pipe completes normally and the response is correct.

With rspack, the compiler's `outputFileSystem` uses Node's native `fs`, whose `ReadStream` does emit `"ready"`. This causes `next()` to fire before the response is written, allowing `express.static` to also serve the file.

## Conditions

All three are required to trigger the bug:

- `@rspack/dev-server` >= 1.2.0
- `devServer.static` pointing to the same path as `output.path`
- `devServer.devMiddleware.writeToDisk: true`

Removing any one of these prevents the corruption.

## Versions

- `@rspack/core`: 1.7.6
- `@rspack/cli`: 1.7.6
- `@rspack/dev-server`: 1.2.1 (overridden via pnpm)
