# rate-limiter

A leaky-bucket rate limiter in Go, safe for concurrent use, with tests.

## How it works

The bucket has a `capacity` and a `leakRate` (requests per second). Each allowed request adds one unit of "water"; water drains at `leakRate`.

- **No background goroutine.** The bucket stores the time of the last check and, on every call, drains `elapsed seconds × leakRate` before deciding. Idle buckets cost nothing.
- **Concurrency-safe.** `AllowRequest` holds a `sync.Mutex` for the drain-and-check step, so concurrent callers can't both take the last slot.
- **Validated config.** `NewLeakyBucket` returns a `ConfigError` when capacity or leak rate is zero or negative.

## Usage

```go
bucket, err := NewLeakyBucket(10, 2) // capacity 10, drains 2 requests/second
if err != nil {
    log.Fatal(err)
}

if bucket.AllowRequest() {
    // handle the request
} else {
    // reject, e.g. with 429 Too Many Requests
}
```

## Tests

Requires Go 1.25+.

```sh
go test -v ./...
```

The tests cover filling the bucket up to capacity, draining over time, and rejecting invalid configuration.
