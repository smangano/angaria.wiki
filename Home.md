# Angaria 1.0.0

Angaria is a C++20 library for bounded inter-process messaging on a single Linux or macOS host. Use recorded Queues for recoverable messages and replay, or ephemeral Queues for live traffic held in bounded shared memory.

[Download 1.0.0](https://github.com/smangano/angaria/releases/tag/v1.0.0) · [Changelog](https://github.com/smangano/angaria/blob/v1.0.0/CHANGELOG.md#100--first-stable-release) · [Milestone 10 completion](https://github.com/smangano/angaria/blob/v1.0.0/docs/milestones/milestone-10-completion.md)

## Start here

| Goal | Guide |
| --- | --- |
| Build the library and run your first example | [Programmer’s Manual](https://github.com/smangano/angaria/wiki/Programmers-Manual) |
| Understand Sessions, Tasks, Queues, and message delivery | [Architecture](https://github.com/smangano/angaria/wiki/Architecture) |
| Configure, inspect, and recover a running application | [Operator’s Manual](https://github.com/smangano/angaria/wiki/Operators-Manual) |
| Choose delivery policies, capacity limits, and retry behavior | [Best Practices](https://github.com/smangano/angaria/wiki/Angaria-Best-Practices) |
| Compare throughput and tail latency or reproduce a benchmark | [Performance](https://github.com/smangano/angaria/wiki/Angaria-Performance) |

The release documentation includes 41 runnable primer lessons, a public API reference, and a five-process application that demonstrates recorded orders, ephemeral telemetry, shutdown, and replay. [Programmer primer](https://github.com/smangano/angaria/blob/v1.0.0/docs/primer.md) · [C++ API](https://github.com/smangano/angaria/blob/v1.0.0/docs/api.md) · [Trading walkthrough](https://github.com/smangano/angaria/blob/v1.0.0/docs/trading-walkthrough.md)

## Project history

The name Angaria is inspired by the historical courier system. The original design page preserves the early sketches of the Registry, message types, and delivery policies. [Namesake](https://en.wikipedia.org/wiki/Angaria_(Roman_law)) · [Original design notes](https://github.com/smangano/angaria/wiki/Angaria) · [Roadmap](https://github.com/smangano/angaria/blob/v1.0.0/ROADMAP.md)
