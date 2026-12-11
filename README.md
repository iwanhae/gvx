# Cross-Platform Benchmark Results

This branch records automated cross-platform `TestE2EMicroBench` latency and host CPU utilization results.

## Latest Summary by Platform and Backend

| Target | Backend | Commit | `host_new` | `getpid` | `open_close` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `linux/amd64` | `systrap` | `18647b73` | 1.28 ms | 2.9 us (103%) | 9.0 us (115%) | 14.1 us (110%) | 4.2 us (107%) | 1.93 ms (181%) | 434.3 us (126%) | 0.2% CPU |
| `linux/arm64` | `systrap` | `18647b73` | 2.73 ms | 3.2 us (102%) | 10.9 us (111%) | 16.3 us (112%) | 5.3 us (105%) | 2.46 ms (178%) | 728.8 us (116%) | 0.3% CPU |
| `windows/amd64` | `systrap` | `18647b73` | 48.98 ms | 405 ns (96%) | 3.0 us (104%) | 35.3 us (107%) | 31.9 us (117%) | 5.92 ms (108%) | 4.10 ms (72%) | 0.8% CPU |
| `windows/amd64` | `whpx` | `18647b73` | 20.83 ms | 11.3 us (102%) | 25.4 us (119%) | 63.1 us (148%) | 53.6 us (162%) | 923.0 us (210%) | 998.1 us (121%) | 0.0% CPU |
| `windows/arm64` | `systrap` | `18647b73` | 95.96 ms | 966 ns (90%) | 5.6 us (104%) | 32.0 us (110%) | 27.8 us (99%) | 16.71 ms (39%) | 17.85 ms (25%) | 0.8% CPU |

## Historical Trend (Last 10 Runs per Target)

### `linux/amd64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-11T05:43:24Z` | `18647b73` | 2.9 us (103%) | 14.1 us (110%) | 4.2 us (107%) | 1.93 ms (181%) | 434.3 us (126%) | 0.2% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 3.0 us (103%) | 15.2 us (115%) | 5.4 us (109%) | 2.35 ms (174%) | 415.9 us (126%) | 0.2% CPU | 0 |

### `linux/arm64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-11T05:43:24Z` | `18647b73` | 3.2 us (102%) | 16.3 us (112%) | 5.3 us (105%) | 2.46 ms (178%) | 728.8 us (116%) | 0.3% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 3.1 us (101%) | 17.8 us (112%) | 6.8 us (105%) | 2.15 ms (180%) | 707.4 us (116%) | 0.3% CPU | 0 |

### `windows/amd64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-11T05:43:24Z` | `18647b73` | 405 ns (96%) | 35.3 us (107%) | 31.9 us (117%) | 5.92 ms (108%) | 4.10 ms (72%) | 0.8% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 566 ns (96%) | 91.4 us (116%) | 75.8 us (112%) | 13.15 ms (101%) | 8.30 ms (67%) | 0.8% CPU | 0 |

### `windows/amd64` (`whpx`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-11T05:43:24Z` | `18647b73` | 11.3 us (102%) | 63.1 us (148%) | 53.6 us (162%) | 923.0 us (210%) | 998.1 us (121%) | 0.0% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 16.6 us (106%) | 158.0 us (178%) | 148.5 us (199%) | 1.77 ms (212%) | 1.74 ms (133%) | 0.0% CPU | 0 |

### `windows/arm64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-11T05:43:24Z` | `18647b73` | 966 ns (90%) | 32.0 us (110%) | 27.8 us (99%) | 16.71 ms (39%) | 17.85 ms (25%) | 0.8% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 1.0 us (74%) | 35.1 us (120%) | 28.6 us (132%) | 14.31 ms (51%) | 17.42 ms (24%) | 1.6% CPU | 0 |

