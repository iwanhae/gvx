# Cross-Platform Benchmark Results

This branch records automated cross-platform `TestE2EMicroBench` latency and host CPU utilization results.

## Latest Summary by Platform and Backend

| Target | Backend | Commit | `host_new` | `getpid` | `open_close` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `linux/amd64` | `systrap` | `7186f047` | 1.51 ms | 3.0 us (103%) | 9.2 us (111%) | 15.2 us (115%) | 5.4 us (109%) | 2.35 ms (174%) | 415.9 us (126%) | 0.2% CPU |
| `linux/arm64` | `systrap` | `7186f047` | 1.77 ms | 3.1 us (101%) | 10.7 us (110%) | 17.8 us (112%) | 6.8 us (105%) | 2.15 ms (180%) | 707.4 us (116%) | 0.3% CPU |
| `windows/amd64` | `systrap` | `7186f047` | 55.68 ms | 566 ns (96%) | 5.1 us (122%) | 91.4 us (116%) | 75.8 us (112%) | 13.15 ms (101%) | 8.30 ms (67%) | 0.8% CPU |
| `windows/amd64` | `whpx` | `7186f047` | 11.08 ms | 16.6 us (106%) | 45.6 us (143%) | 158.0 us (178%) | 148.5 us (199%) | 1.77 ms (212%) | 1.74 ms (133%) | 0.0% CPU |
| `windows/arm64` | `systrap` | `7186f047` | 84.71 ms | 1.0 us (74%) | 6.2 us (91%) | 35.1 us (120%) | 28.6 us (132%) | 14.31 ms (51%) | 17.42 ms (24%) | 1.6% CPU |

## Historical Trend (Last 10 Runs per Target)

### `linux/amd64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-11-30T16:57:39Z` | `7186f047` | 3.0 us (103%) | 15.2 us (115%) | 5.4 us (109%) | 2.35 ms (174%) | 415.9 us (126%) | 0.2% CPU | 0 |

### `linux/arm64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-11-30T16:57:39Z` | `7186f047` | 3.1 us (101%) | 17.8 us (112%) | 6.8 us (105%) | 2.15 ms (180%) | 707.4 us (116%) | 0.3% CPU | 0 |

### `windows/amd64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-11-30T16:57:39Z` | `7186f047` | 566 ns (96%) | 91.4 us (116%) | 75.8 us (112%) | 13.15 ms (101%) | 8.30 ms (67%) | 0.8% CPU | 0 |

### `windows/amd64` (`whpx`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-11-30T16:57:39Z` | `7186f047` | 16.6 us (106%) | 158.0 us (178%) | 148.5 us (199%) | 1.77 ms (212%) | 1.74 ms (133%) | 0.0% CPU | 0 |

### `windows/arm64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-11-30T16:57:39Z` | `7186f047` | 1.0 us (74%) | 35.1 us (120%) | 28.6 us (132%) | 14.31 ms (51%) | 17.42 ms (24%) | 1.6% CPU | 0 |

