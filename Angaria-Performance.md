# Performance in Angaria 1.0.0

The release benchmarks compare recorded Angaria and classic nanomsg IPC on macOS ARM64, Linux ARM64, and hosted Linux x86-64. They use matched fixed and mixed payloads and count verified completions. Angaria retains accepted messages for replay. In Required mode the throughput count also includes completed processing acknowledgments. Delivery p99 measures the tail from offer to receive. [Release benchmark report and graph](https://github.com/smangano/angaria/blob/v1.0.0/benchmarks/results/release-1-0-0/REPORT.md) · [Comparison scope](https://github.com/smangano/angaria/blob/v1.0.0/docs/nanomsg-comparison.md)

## Hosted Linux x86-64 example

These are medians from six trials per profile. One producer sent 64-byte payloads to one consumer at saturation, with 64 Queue credits for Angaria. [Full platform and workload results](https://github.com/smangano/angaria/blob/v1.0.0/benchmarks/results/release-1-0-0/REPORT.md#transport-against-nanomsg)

| Transport | Verified throughput (thousand messages/s) | Delivery p99 (µs) |
| --- | ---: | ---: |
| Angaria None | 1,152.8 | 71.2 |
| Angaria Required | 699.0 | 127.7 |
| nanomsg | 384.2 | 43.9 |

The Linux ARM64 mixed-payload None release comparisons showed higher p99 and lower throughput than the staging build. The same-binary control showed wide p99 variation, and the size of the difference remains unexplained. The release report includes the original cohort and its repeat. The separate FIX and JSON comparisons vary payload type and size. [Linux ARM64 follow-up](https://github.com/smangano/angaria/blob/v1.0.0/benchmarks/results/release-1-0-0/REPORT.md#linux-arm64-mixed-payload-none-follow-up) · [FIX and JSON benchmarks](https://github.com/smangano/angaria/blob/v1.0.0/benchmarks/results/milestone-10-independent-review/BENCHMARKS.md)

## Measure your deployment

1. Use the same host, CPU placement, filesystem, build mode, and application workload for comparisons. Run enough repetitions to see the spread. Record the acknowledgment policy, Queue credit, payload lengths, and offered load. [Benchmark environments](https://github.com/smangano/angaria/blob/v1.0.0/docs/performance-environments.md)
2. Keep verified throughput and tail latency as separate metrics. Compare sparse traffic and saturation if both occur in production. [Public benchmark guide](https://github.com/smangano/angaria/blob/v1.0.0/docs/public-runtime-performance.md)
3. For segmented recorded logs, use the segment-size sweep on the deployment filesystem. Measure the balance between tail latency, throughput, and segment rotation on that system. [Segment-size tuning](https://github.com/smangano/angaria/blob/v1.0.0/docs/public-runtime-performance.md#tune-producer-segment-size)

[Report and evidence index](https://github.com/smangano/angaria/blob/v1.0.0/benchmarks/results/README.md) · [Release evidence replay](https://github.com/smangano/angaria/blob/v1.0.0/benchmarks/results/release-1-0-0/REPORT.md#restore-and-replay)
