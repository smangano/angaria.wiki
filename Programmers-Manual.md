# Programmer’s Manual for Angaria 1.0.0

## Build the release

Use CMake 3.20 or newer, Git, Boost 1.70 or newer, and a C++20 toolchain with `<stop_token>` support. Use Xcode 26 or newer on macOS. The default test build also needs GoogleTest and Python 3.9 or newer. CMake fetches the pinned cpptoml and RE2 sources at configure time. [Build requirements and offline configuration](https://github.com/smangano/angaria/blob/v1.0.0/README.md#build-and-test)

```sh
git clone --branch v1.0.0 --depth 1 https://github.com/smangano/angaria.git
cd angaria
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 3
ctest --test-dir build --output-on-failure
```

The default build produces a static library. Use a separate build directory with `-DBUILD_SHARED_LIBS=ON` for a shared library. When adding Angaria as a CMake subdirectory, link the `angaria` target in either mode. [Library linkage](https://github.com/smangano/angaria/blob/v1.0.0/README.md#library-linkage)

## Receive and replay your first messages

Run these from the checkout after building. The first example creates a fresh Session and exchanges recorded messages. The second reopens that Session, replays the accepted records, and exports a portable capture. [Runnable examples and expected results](https://github.com/smangano/angaria/blob/v1.0.0/docs/primer.md#18-replay-accepted-messages-and-export-a-capture)

```sh
example_dir=$(mktemp -d "${TMPDIR:-/tmp}/angaria-example.XXXXXX")
./build/angaria_primer_15_receive "$example_dir/session"
./build/angaria_primer_18_log_replay "$example_dir/session" "$example_dir/capture.bin"
```

## Learn the public API

1. Create or attach to a Session and use the Registry to define Tasks and exact message schemas. [Start the programmer primer](https://github.com/smangano/angaria/blob/v1.0.0/docs/primer.md#a-few-ideas-before-the-code)
2. Run a producer and consumer on a recorded Queue. Handle the publication result, then choose Required or None acknowledgment for your Source. [Publication outcomes](https://github.com/smangano/angaria/blob/v1.0.0/docs/direct-publication.md) · [Receive results](https://github.com/smangano/angaria/blob/v1.0.0/docs/api.md#messages-and-receive-events)
3. Copy a borrowed message before its view expires if you need the payload after the next receive. In Required mode, acknowledge the delivery token after completing the associated work. [Borrow lifetime](https://github.com/smangano/angaria/blob/v1.0.0/docs/endpoint-waits.md#receive-progress-and-borrows)
4. Expand to multiple inputs or destinations, bounded waits, and ephemeral delivery. [Source selection](https://github.com/smangano/angaria/blob/v1.0.0/docs/source-selection-contract.md) · [Publishing](https://github.com/smangano/angaria/blob/v1.0.0/docs/publishing-contract.md) · [Endpoint waits](https://github.com/smangano/angaria/blob/v1.0.0/docs/endpoint-waits.md) · [Ephemeral Queues](https://github.com/smangano/angaria/blob/v1.0.0/docs/ephemeral-queue.md)
5. Run all five processes together and inspect a full telemetry Queue, order capacity, orderly shutdown, and targeted replay. [Five-process release walkthrough](https://github.com/smangano/angaria/blob/v1.0.0/docs/trading-walkthrough.md)

[Public C++ API and headers](https://github.com/smangano/angaria/blob/v1.0.0/docs/api.md#headers) · [TOML configuration](https://github.com/smangano/angaria/blob/v1.0.0/docs/configuration.md) · [Architecture](https://github.com/smangano/angaria/wiki/Architecture)
