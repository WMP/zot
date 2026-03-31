# feat: stream blobs to clients while fetching from upstream on-demand

Closes #1395

## Summary

When on-demand sync is enabled, clients requesting a blob not yet in local cache had to wait for zot to fully download it from the upstream registry before serving. For large layers this caused HTTP 504 gateway timeouts and poor pull UX.

This PR adds a `Stream` option to the per-registry sync config. When enabled, blobs are streamed directly to the requesting client **while simultaneously being written to local storage** — eliminating the wait.

## Configuration

```json
{
  "extensions": {
    "sync": {
      "registries": [
        {
          "urls": ["https://registry-1.docker.io"],
          "onDemand": true,
          "stream": true
        }
      ]
    }
  }
}
```

## How it works

### First client (blob not cached, not in-flight)

```
upstream ──[read]──> copy goroutine ──> storagePipe ──> FullBlobUpload (always completes)
                          │
                          └──> clientPipe ──> HTTP response (tolerates disconnect)
```

- A background goroutine reads from the upstream registry and writes to two independent pipes: one for local storage, one for the client.
- If the client disconnects mid-stream, the storage write continues to completion so the blob lands in cache.
- Uses `regclient.BlobGet()` to fetch individual blobs as a live HTTP stream.

### Subsequent clients (blob in-flight)

- HTTP headers (`Content-Length`, `Docker-Content-Digest`) are sent immediately and flushed, keeping the gateway connection alive.
- The client waits on a done channel until the first download completes, then is served from local cache.
- No duplicate upstream fetches — deduplication via `mutex` + `map[digest]struct{}`.

### Other scenarios

| Scenario | Behavior |
|----------|----------|
| Blob already cached | Served from local storage (no change) |
| First client disconnects | Storage write continues; waiting clients unblocked normally |
| Waiting client disconnects | No impact on download or other clients |
| Upstream fails mid-download | Error propagated; partial blob rolled back (`FullBlobUpload` is atomic) |
| `Stream: false` or sync not configured | Current behavior (404 if blob not found) |
| Range request for in-flight blob | Falls through to 404 (range requests are for resumable pulls of cached blobs) |

## HA / Cluster mode

No additional changes needed. Zot's cluster mode uses SipHash-based routing (`ComputeTargetMember`) to deterministically route all requests for the same repository to the same cluster member. The in-memory inflight map is per-instance, which is correct under this routing guarantee.

## Files changed

| File | Change |
|------|--------|
| `pkg/extensions/config/sync/config.go` | Added `Stream bool` field to `RegistryConfig` |
| `pkg/extensions/sync/sync.go` | Extended `Service` interface with `GetBlobStream()` and `IsStreamEnabled()` |
| `pkg/extensions/sync/service.go` | Implemented `GetBlobStream()` using `regclient.BlobGet()` |
| `pkg/extensions/sync/on_demand.go` | Added `SyncBlobOnDemand()` with inflight deduplication and `BlobDownloadDone()` callback |
| `pkg/api/controller.go` | Extended `SyncOnDemand` interface with new methods |
| `pkg/api/routes.go` | Modified `GetBlob()` to stream on cache miss; added `handleBlobStream()` and `streamBlobFromUpstream()` helpers |

## Design references

- **distribution/distribution** [`proxyblobstore.go`](https://github.com/distribution/distribution/blob/main/registry/proxy/proxyblobstore.go): Uses `io.MultiWriter` for simultaneous client + cache write. Our approach adapts this for zot's `FullBlobUpload(io.Reader)` API using `io.Pipe`.
- **Harbor** [`proxy/controller.go`](https://github.com/goharbor/harbor/blob/main/src/controller/proxy/controller.go): Streams to client from upstream, caches via a separate fetch (doubles bandwidth). We avoid the double-fetch.

## Test plan

- [ ] Existing sync tests pass: `go test -tags sync ./pkg/extensions/sync/...`
- [ ] Existing API tests pass: `go test ./pkg/api/...`
- [ ] Build succeeds: `go build -tags sync ./...`
- [ ] Manual: `docker pull` a large image through a zot instance with `stream: true`, verify no 504 and immediate layer data flow
- [ ] Manual: Pull the same image from two clients simultaneously, verify only one upstream fetch occurs
- [ ] Manual: Cancel first client mid-pull, verify blob still lands in cache and second client succeeds
