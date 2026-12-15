# Benchmarking

Fast-KV includes a sequential TCP client, a concurrent SET workload and a reactor comparison. Run benchmarks against an isolated server with no application data. These tools measure client-observed round-trip latency, including socket and scheduling overhead.

## Build

```sh
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release -j4
```

## Single-client workload

Start a dedicated server from a temporary working directory to isolate its append-only log:

```sh
root="$PWD"
workdir="$(mktemp -d)"
(cd "$workdir" && exec "$root/build-release/fast-kv" 6379 8388608)
```

In another terminal, from the repository root:

```sh
./build-release/benchmark_client 10000
./build-release/benchmark_client 50000
```

## Concurrent SET workload

With the dedicated server running on port 6379:

```sh
python3 benchmarks/benchmark_fast_kv.py
```

The script pre-fills 10,000 keys and measures 10,000 overwrites per run with 1, 10 and 50 persistent connections. It checks responses and reports the median throughput, mean latency and p95 latency across three runs for each client count.

Stop the dedicated server when finished.

## Reactor comparison

```sh
python3 benchmarks/compare_event_loops.py ./build-release/fast-kv --clients 12 --requests 150 --idle 150 --repeats 3
```

This script starts isolated server instances and compares the native reactor with the poll fallback.

## Reporting measurements

Record the commit, OS, CPU, compiler, build configuration, persistence policy, payload size, client count and workload with measured results. Single-node results do not establish cluster-wide throughput, and process restart recovery does not establish power-loss durability.
