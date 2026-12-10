# Best Practices for Angaria 1.0.0

## Select delivery by workload

- **Record work you need to recover or inspect.** Choose a recorded Queue and plan the history window and producer budgets. Use ephemeral Queues for replaceable live traffic whose history the application can discard. [Recorded Queues](https://github.com/smangano/angaria/blob/v1.0.0/docs/recorded-queue.md) · [Ephemeral Queues](https://github.com/smangano/angaria/blob/v1.0.0/docs/ephemeral-queue.md)
- **Separate critical traffic from noisy traffic.** Put flows such as orders and telemetry on separate producer Tasks with their own Queue limits and, where recorded, their own byte and record budgets. Monitor the shared filesystem as well as the individual budgets. [Producer isolation lesson](https://github.com/smangano/angaria/blob/v1.0.0/docs/primer.md#26-give-orders-and-telemetry-separate-producer-budgets) · [Resource inspection](https://github.com/smangano/angaria/blob/v1.0.0/docs/operator-inspection.md#observe-a-producer-or-queue)
- **Plan separately for processing and transport.** Choose Required if you need to record processing completion. Acknowledge only after the application has completed its work. Make effects safe to repeat if a message may be redelivered after a restart or release. [Receive and processing progress](https://github.com/smangano/angaria/blob/v1.0.0/docs/public-runtime-admission.md#receiving-and-processing-progress)

## Handle pressure and uncertain sends

- Treat `QueueFull` as a known rejection for the reported destination. For a reliable direct Queue, use a bounded cancelable `send_wait` when waiting is appropriate. If you retry a rejected publication, preserve its ID and bytes. [Direct publication](https://github.com/smangano/angaria/blob/v1.0.0/docs/direct-publication.md) · [Producer credit wait](https://github.com/smangano/angaria/blob/v1.0.0/docs/endpoint-waits.md#direct-writer-credit-wait)
- Resolve `OutcomeUnknown` with the public publication status lookup and the same publication ID. For Partial Publishing, use the cumulative result to retry only the rejected destinations. [Publication outcomes](https://github.com/smangano/angaria/blob/v1.0.0/docs/api.md#publication-outcomes-and-output-buffers) · [Partial Publishing](https://github.com/smangano/angaria/blob/v1.0.0/docs/publishing-contract.md)
- Treat `LogFull` as a producer storage limit. Alert on headroom and use an explicit retention policy when the recorded profile supports reclamation. Acknowledgment or credit return alone leaves committed history retained. [Producer log limits and reclamation](https://github.com/smangano/angaria/blob/v1.0.0/docs/producer-log.md#recorded-retention-and-reclamation)

## Prepare for replacement

Register and activate the complete topology before opening endpoints. Keep a fresh Session configuration for upgrades that change sealed topology or native compatibility. Stop both ephemeral endpoints and reopen them together after a `QueueReset`. Test process replacement, a stalled peer, a full Queue and graceful shutdown using the exact deployment profile. [Native qualification and operating limits](https://github.com/smangano/angaria/blob/v1.0.0/docs/milestones/milestone-10-native-qualification.md) · [Five-process release walkthrough](https://github.com/smangano/angaria/blob/v1.0.0/docs/trading-walkthrough.md)

Benchmark with your payload lengths, Queue credit, and call pattern. Match both the throughput and tail-latency requirements of the application, including when consumer work slows down. [Performance guide](https://github.com/smangano/angaria/wiki/Angaria-Performance)
