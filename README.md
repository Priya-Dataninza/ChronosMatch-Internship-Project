# ChronosMatch

ChronosMatch is an educational low-latency trading-engine prototype. It
demonstrates a memory-mapped order queue, a Cython limit-order book, an
asyncio market simulator, a terminal dashboard, and asynchronous SQLite
trade auditing. It is not connected to a real exchange and is not production
trading software.

## Demo overview

Start the web demo from the project root:

```powershell
python manage.py runchronos
```

Open `http://127.0.0.1:8000/`. The page provides engine controls, a manual
limit-order ticket, a 200-order crossing demo, a live order book, recent
executions, queue health, and matching-latency charts.

### Order flow

```mermaid
flowchart LR
    A["Manual ticket, demo button, or simulator"] --> B["Gateway validates order"]
    B --> C["shared.bin memory-mapped queue"]
    C --> D["Engine consumes order"]
    D --> E["Order book matches by price-time priority"]
    E -->|"Fill records"| F["Async SQLite trade ledger"]
    E -->|"Unfilled quantity"| G["Resting order book"]
    F --> H["Dashboard: recent executions"]
    G --> I["Dashboard: live order book"]
```

### What the latency chart measures

```mermaid
flowchart LR
    A["Order leaves queue"] --> B["Start timer"]
    subgraph Measured["Measured matching call"]
        B --> C["order_book.process_incoming"]
        C --> D["Stop timer"]
    end
    D --> E["Last, average, and max latency"]
    E --> F["Engine status API"]
    F --> G["Dashboard cards and chart"]
```

The timer covers the local matching-engine call only. Queue waiting, order
generation, SQLite writing, browser refresh, and network or exchange
round-trip time are not included. The browser's processing-rate figure is a
separate orders-per-second estimate based on successive engine status polls.

## Architecture

The simulator submits integer orders to `ipc.order_gateway`. The gateway and
consumer share `shared.bin`, a file-backed memory map in the project root.
Its 16-byte header contains monotonically increasing write/read positions;
each 16-byte record stores an unsigned 32-bit order ID, price in cents,
quantity, and side (`1` = BUY, `2` = SELL). The configured queue holds
1,000,000 records. Processes coordinate updates with a cross-process file
lock; producers publish batches atomically, and consumers copy/dequeue a
record under the lock before matching it outside the critical section.

The consumer uses the Cython engine when the extension is built and loadable.
Matching uses typed C structs and pointers in a `nogil` section, enforces
price-time priority, and returns execution records after matching. If the
extension cannot load, ChronosMatch reports a warning and uses the Python
reference engine so that the demo remains usable.

The curses dashboard can run its own consumer and separate SQLite writer.
Executed fills are stored in `ledger.db` in the `executed_trades` table.
The standalone `src.mmap_ring_buffer.RingBuffer` is retained as a smaller
ring-buffer example and is not the live `shared.bin` bus.
The Django API reads the engine heartbeat and latency aggregates from the
same SQLite/WAL database as the audited executions.

## Setup

Use Python 3.10 or newer. From the project root:

```powershell
python -m pip install -r requirements.txt
python setup.py build_ext --inplace
```

Building the Cython extension requires a working C compiler. On Windows,
install the Microsoft C++ Build Tools. If a security policy prevents loading
the compiled extension, the application will warn and use the Python
fallback; that mode is functional but is not a low-latency performance mode.

## Run

### Django web dashboard

Install the requirements and build the Cython extension once:

```powershell
python -m pip install -r requirements.txt
python setup.py build_ext --inplace
```

Start the engine and Django web server together:

```powershell
python manage.py runchronos
```

Open `http://127.0.0.1:8000/`. The page refreshes queue depth, engine status,
average/last/maximum match latency, the top 10 aggregated resting bid/ask
price levels, and recent audited fills automatically.
Submit manual BUY/SELL limit orders from the order ticket. Stop the combined
demo with `Ctrl+C`; the engine writes its final metrics and drains its audit
queue before exiting. To run the web server separately, use
`python manage.py runserver` and run `python -m ipc.engine_core` in another
terminal.

The web dashboard also provides Engine on/off controls and a one-shot
200-order demo button. Start the engine before queuing the demo batch; it
generates 100 randomized crossing BUY/SELL pairs so the matching engine can
produce fills. The batch is queued behind any existing orders, and the page
shows fills only after they are processed. Live bid/ask order totals and a
two-minute sampled latency chart help explain the matching flow during a demo.
Use `python manage.py runchronos` when you want the dashboard to manage the
engine lifecycle; an engine started independently from another terminal can
only be stopped from that terminal.

The web server and engine both use the project-root `shared.bin`.
The development server is intended for local demos only; `DEBUG=True`, the
development key, and host configuration must be changed before deployment.
The dashboard reports engine-call latency measured locally around each
matching call; this is not network or exchange round-trip latency.

For a complete dashboard demonstration, start the dashboard first:

```powershell
python dashboard/latency_dashboard.py
```

In another terminal, generate and submit orders:

```powershell
python -m src.main --orders 1000000 --delay 0 --progress-every 100000
```

`--delay 0` submits batches of up to 256 orders. Add `--verbose`
to print every order; per-order console output reduces throughput. The
simulator reports submitted orders and producer throughput; the web dashboard
shows engine processing rate. Submitted orders are not the same as executed
trades. To run the engine without the dashboard, use
`python -m ipc.engine_core` in one terminal and the simulator command in
another. Do not start both consumers against the same queue at once.

To check the dashboard without starting the engine or simulator:

```powershell
python dashboard/latency_dashboard.py --demo
```

The dashboard uses curses. On Windows the `windows-curses` dependency is
installed by `requirements.txt`.

## Tests and IPC benchmark

Run the unit tests from the project root:

```powershell
python -m unittest discover -v
```

The million-order IPC benchmark is an explicit, longer-running command:

```powershell
python -m tests.test_ipc_million
```

It resets `shared.bin` before running. Stop all producers and consumers first,
and preserve any pending orders you need before using the benchmark. The
benchmark isolates mmap transport and uses the Python reference book; it is
not an end-to-end simulator throughput or Cython latency result.

The matching-engine latency benchmark compares the Python fallback against
the compiled Cython engine using the same 100,000-call crossing workload:

```powershell
python -m tests.benchmark_matching_latency
```

The script reports median, p95, and p99 local call latency. Run it with both
implementations on the same machine and repeat the benchmark when making
performance claims. These numbers measure only in-process matching calls, not
network, gateway, queue, exchange, or end-to-end round-trip latency.

### Verification results

The following results were measured on the project development machine:

| Verification | Result |
|---|---|
| Unit tests | 60 tests passed |
| Million-order IPC benchmark | 1,000,000 of 1,000,000 orders processed; 0 invalid records |
| Million-order elapsed time | 12.91 seconds |
| Million-order IPC throughput | 77,443 orders/sec |
| Matching benchmark workload | 100,000 matching calls across 5 rounds |

The matching benchmark compared the pure-Python fallback and the compiled
Cython engine using the same crossing workload:

| Latency metric | Python fallback | Cython engine | Change |
|---|---:|---:|---:|
| Median/p50 | 1.2 microseconds | 0.5 microseconds | 58.3% lower |
| p95 | 80.5 microseconds | 0.9 microseconds | 98.9% lower |
| p99 | 108.6 microseconds | 1.9 microseconds | 98.3% lower |

These are in-process matching-call measurements, not network latency or
exchange round-trip time. The IPC benchmark uses the Python reference matching
book and measures mmap transport plus matching; it is not an end-to-end
Cython market-simulation benchmark. Re-run both benchmarks after rebuilding
the Cython extension and report hardware, OS, Python, compiler, and load
conditions when publishing or sharing results.

## Measurement notes

The dashboard reports per-order processing time measured around the engine
call. The Cython engine also tracks its matching-call latency in nanoseconds.
Neither value is a measured exchange/network round trip, and no specific
50-microsecond or 100,000-orders/second result is guaranteed. Results depend
on the build, machine, operating system, and queue load. Benchmark the built
extension separately from the fallback before making performance claims.


