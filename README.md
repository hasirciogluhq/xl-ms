# xl-ms

Durations, byte sizes and relative times as people write them, for [xlang](https://github.com/hasirciogluhq/xlang): `"1h 30m"`
to milliseconds and back, `1.2 MB`, `3 minutes ago`.

[![ci](https://github.com/hasirciogluhq/xl-ms/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-ms/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-ms
xl pkg install
```

## Usage

```xlang
from "std" import println
from "github.com/hasirciogluhq/xl-ms" import parseDuration, formatDuration, formatBytes, timeAgo, nowMs, MINUTE

@entry fn main() -> i32 {
    println("{}", parseDuration("1h 30m").unwrapOr(0))        // 5400000
    println("{}", &formatDuration(5 * MINUTE))                // 5m
    println("{}", &formatBytes(1234567))                      // 1.2 MB
    println("{}", &timeAgo(nowMs() - 3 * MINUTE, nowMs()))    // 3 minutes ago
    return 0
}
```

### Durations

A duration is an `i64` of milliseconds. `SECOND`, `MINUTE`, `HOUR`, `DAY`, `WEEK`, `MONTH` (30 days) and `YEAR` (365 days) are
constants of that kind.

| Function | Result |
|---|---|
| `parseDuration("1.5 hours")` | `Some(5400000)` |
| `formatDuration(300000)` | `5m` |
| `formatDurationLong(300000)` | `5 minutes` |
| `formatDurationExact(5400000)` | `1h 30m` |

`parseDuration` returns `None` for text that is no duration. It reads `ms`, `s`, `m`, `h`, `d`, `w`, `mo`, `y` and their longer
names in any case, several parts in a row (`"1h 30m"`), a sign in front, and a bare number as milliseconds.

`formatDuration` and `formatDurationLong` round to the largest unit, up to days: 90 minutes are `2h`. `formatDurationExact` drops
nothing, and `parseDuration` reads its result back to the same value.

### Byte sizes

| Function | Result |
|---|---|
| `formatBytes(1234567)` | `1.2 MB` (powers of 1000) |
| `formatBytesBinary(1234567)` | `1.2 MiB` (powers of 1024) |
| `parseBytes("1.5 MB")` | `Some(1500000)` |

In `parseBytes`, `k`, `kB`, `M`, `MB`, ... are powers of 1000 and `Ki`, `KiB`, `Mi`, `MiB`, ... powers of 1024, in any case.

### Relative times

`timeAgo(then, now)` takes two times in milliseconds since 1970; `nowMs()` is the current one, to the second.

| Call | Result |
|---|---|
| `timeAgo(then, now)` | `3 minutes ago`, `in 2 hours`, `just now` |
| `timeAgoShort(then, now)` | `3m ago`, `in 2h` |
| `timeAgo(then, now, Language.Turkish)` | `3 dakika önce`, `2 saat sonra`, `az önce` |
| `timeAgoShort(then, now, Language.Turkish)` | `3 dk önce`, `2 sa sonra` |

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
