# Cross-Platform Benchmark Results

This branch records automated cross-platform `TestE2EMicroBench` latency and host CPU utilization results.

## Latest Summary by Platform and Backend

| Target | Backend | Commit | `host_new` | `getpid` | `open_close` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `linux/amd64` | `systrap` | `13420071` | 1.48 ms | 4.8 us (104%) | 14.9 us (115%) | 23.8 us (120%) | 7.4 us (108%) | 2.76 ms (184%) | 568.9 us (124%) | 0.4% CPU |
| `linux/arm64` | `systrap` | `13420071` | 79.10 ms | 2.6 us (101%) | 9.5 us (111%) | 12.2 us (108%) | 4.3 us (103%) | 1.24 ms (188%) | 375.0 us (113%) | 0.2% CPU |
| `windows/amd64` | `systrap` | `13420071` | 64.17 ms | 852 ns (98%) | 6.1 us (117%) | 64.9 us (113%) | 53.2 us (110%) | 10.88 ms (137%) | 7.06 ms (79%) | 4.6% CPU |
| `windows/amd64` | `whpx` | `13420071` | 21.70 ms | 31.3 us (104%) | 69.9 us (134%) | 119.8 us (166%) | 100.0 us (186%) | 2.27 ms (220%) | 2.69 ms (122%) | 0.0% CPU |
| `windows/arm64` | `systrap` | `13420071` | 118.49 ms | 1.0 us (75%) | 5.7 us (91%) | 29.1 us (115%) | 26.7 us (102%) | 22.47 ms (28%) | 21.79 ms (16%) | 0.8% CPU |

## Historical Trend (Last 10 Runs per Target)

### `linux/amd64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-14T22:04:08Z` | `13420071` | 4.8 us (104%) | 23.8 us (120%) | 7.4 us (108%) | 2.76 ms (184%) | 568.9 us (124%) | 0.4% CPU | 0 |
| `2026-12-13T13:04:05Z` | `13420071` | 4.4 us (104%) | 20.5 us (114%) | 7.2 us (106%) | 3.11 ms (186%) | 446.4 us (124%) | 0.4% CPU | 0 |
| `2026-12-11T05:43:24Z` | `18647b73` | 2.9 us (103%) | 14.1 us (110%) | 4.2 us (107%) | 1.93 ms (181%) | 434.3 us (126%) | 0.2% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 3.0 us (103%) | 15.2 us (115%) | 5.4 us (109%) | 2.35 ms (174%) | 415.9 us (126%) | 0.2% CPU | 0 |

### `linux/arm64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-14T22:04:08Z` | `13420071` | 2.6 us (101%) | 12.2 us (108%) | 4.3 us (103%) | 1.24 ms (188%) | 375.0 us (113%) | 0.2% CPU | 0 |
| `2026-12-13T13:04:05Z` | `13420071` | 2.6 us (101%) | 11.9 us (108%) | 4.1 us (102%) | 1.30 ms (168%) | 392.0 us (113%) | 0.2% CPU | 0 |
| `2026-12-11T05:43:24Z` | `18647b73` | 3.2 us (102%) | 16.3 us (112%) | 5.3 us (105%) | 2.46 ms (178%) | 728.8 us (116%) | 0.3% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 3.1 us (101%) | 17.8 us (112%) | 6.8 us (105%) | 2.15 ms (180%) | 707.4 us (116%) | 0.3% CPU | 0 |

### `windows/amd64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-14T22:04:08Z` | `13420071` | 852 ns (98%) | 64.9 us (113%) | 53.2 us (110%) | 10.88 ms (137%) | 7.06 ms (79%) | 4.6% CPU | 0 |
| `2026-12-13T13:04:05Z` | `13420071` | 735 ns (95%) | 63.8 us (116%) | 56.9 us (118%) | 10.64 ms (114%) | 7.15 ms (84%) | 3.1% CPU | 0 |
| `2026-12-11T05:43:24Z` | `18647b73` | 405 ns (96%) | 35.3 us (107%) | 31.9 us (117%) | 5.92 ms (108%) | 4.10 ms (72%) | 0.8% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 566 ns (96%) | 91.4 us (116%) | 75.8 us (112%) | 13.15 ms (101%) | 8.30 ms (67%) | 0.8% CPU | 0 |

### `windows/amd64` (`whpx`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-14T22:04:08Z` | `13420071` | 31.3 us (104%) | 119.8 us (166%) | 100.0 us (186%) | 2.27 ms (220%) | 2.69 ms (122%) | 0.0% CPU | 0 |
| `2026-12-13T13:04:05Z` | `13420071` | 21.2 us (100%) | 120.7 us (161%) | 101.1 us (168%) | 2.44 ms (229%) | 1.88 ms (128%) | 0.8% CPU | 0 |
| `2026-12-11T05:43:24Z` | `18647b73` | 11.3 us (102%) | 63.1 us (148%) | 53.6 us (162%) | 923.0 us (210%) | 998.1 us (121%) | 0.0% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 16.6 us (106%) | 158.0 us (178%) | 148.5 us (199%) | 1.77 ms (212%) | 1.74 ms (133%) | 0.0% CPU | 0 |

### `windows/arm64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-14T22:04:08Z` | `13420071` | 1.0 us (75%) | 29.1 us (115%) | 26.7 us (102%) | 22.47 ms (28%) | 21.79 ms (16%) | 0.8% CPU | 0 |
| `2026-12-13T13:04:05Z` | `13420071` | 941 ns (91%) | 30.1 us (125%) | 24.8 us (136%) | 19.63 ms (26%) | 18.84 ms (18%) | 1.6% CPU | 0 |
| `2026-12-11T05:43:24Z` | `18647b73` | 966 ns (90%) | 32.0 us (110%) | 27.8 us (99%) | 16.71 ms (39%) | 17.85 ms (25%) | 0.8% CPU | 0 |
| `2026-11-30T16:57:39Z` | `7186f047` | 1.0 us (74%) | 35.1 us (120%) | 28.6 us (132%) | 14.31 ms (51%) | 17.42 ms (24%) | 1.6% CPU | 0 |

