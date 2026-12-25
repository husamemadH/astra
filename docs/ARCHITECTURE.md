# Architecture

These views describe the current implementation. Start with the request flow, then use the scheduling, lifecycle, and benchmark diagrams to follow the boundaries between threads and processes.

## Request flow

```mermaid
flowchart LR
  writer[Client writer] -->|BEGIN / DATA / END over TCP| acceptor[Server acceptor]
  acceptor --> baseline[Baseline: same thread]
  acceptor --> per[Thread per connection]
  acceptor --> queue[Bounded queue]
  queue --> pool[Fixed workers]
  baseline --> handler[Shared RequestHandler]
  per --> handler
  pool --> handler
  handler -->|ordered ACK over TCP| reader[Client reply reader]
  reader -->|release pipeline permit| writer
  handler --> counters[synchronized or LongAdder counters]
  handler --> registry[Active registry]
  registry --> history[Bounded closed history]
```

The acceptor receives a **socket**, not a decoded request. Its scheduling strategy assigns the socket to a handler. The diagram's TCP arrow represents the client's byte stream; parsing takes place only inside the shared handler.

1. `Main` parses CLI options and builds `ServerConfig` or `ClientConfig`.
2. `TcpServer` binds a listening socket. Every accepted connection gets a unique registry entry.
3. A scheduling strategy executes `ConnectionTask`. The pool queues entire connections.
4. `RequestHandler` uses `Protocol.Reader` to read exact frame lengths. It validates order, payload size, and optionally checksum.
5. Valid DATA chunks update connection-local totals and the chosen shared counters. Valid END completes a request and sends ACK.
6. `LoadClient` checks that ACK matches the head of its outstanding-request queue, records latency, and releases a semaphore permit.
7. EOF, errors, timeouts, and shutdown converge on socket closure and exactly-once finalization into history.
8. `BenchmarkRunner` launches separate server/client JVMs, records measurement boundaries, and uses server byte deltas divided by server elapsed time for primary throughput.

## Scheduling and admission

Each accepted socket is registered before it is assigned. The three paths share the same handler; the pool limits both running handlers and waiting sockets.

```mermaid
flowchart TD
  accept[Acceptor: accept socket] --> register[Create active registry entry]
  register --> choice{Server design}
  choice -->|baseline| inline[Run on acceptor thread]
  choice -->|thread per connection| thread[Start platform thread]
  choice -->|pool| submit{Submit to fixed pool}
  submit -->|worker available| worker[Worker runs connection task]
  submit -->|workers busy, queue has space| queue[Bounded socket queue]
  queue --> worker
  submit -->|queue full| reject[Close socket: overload rejection]
  inline --> handler[Shared request handler]
  thread --> handler
  worker --> handler
  handler --> finish[Close and finalize registry entry]
  reject --> finish
```

The baseline cannot accept another socket while its handler runs. A pool worker handles a connection until it closes, rather than returning to the queue after each request. Thread-start failure and shutdown also close affected connections.

## Protocol and pipelining

```mermaid
sequenceDiagram
  participant W as Client writer
  participant P as Pending queue and permits
  participant H as Server handler
  participant R as Client reply reader
  W->>P: Acquire permit and publish request metadata
  W->>H: BEGIN, DATA chunks, END over TCP
  Note over H: Validate ID, length and optional CRC32
  H-->>R: ACK with ID and accepted bytes
  R->>P: Check and remove head; record latency
  R->>P: Release permit
  Note over W,R: Writer may send more requests before earlier ACKs arrive
```

This shows one successful request on one connection. The handler processes frames sequentially and forbids interleaved request IDs; pipelining allows complete requests to be outstanding while replies are pending. A protocol error attempts an ERROR reply and closes the connection. The reader consumes DATA in bounded chunks, so payload size does not require an equally large in-memory buffer.

## Connection lifecycle

```mermaid
stateDiagram-v2
  [*] --> Queued: socket accepted and registered
  Queued --> Processing: connection task starts
  Queued --> Closed: queue timeout, rejection, shutdown or start failure
  Processing --> Closed: EOF, protocol or I/O error
  Processing --> Closed: idle timeout or shutdown
  Closed --> [*]: finalized into bounded history
```

`Queued` is the registry's name for an accepted entry that has not started, including the brief admission period for non-pool designs. Maintenance checks queue and idle deadlines; closing a processing socket lets its handler finish before finalization. History evicts its oldest entry when full.

## Benchmark orchestration

```mermaid
sequenceDiagram
  participant B as Benchmark runner JVM
  participant S as Server JVM
  participant C as Load client JVM
  participant F as Output directory
  B->>F: Write config, environment and trial plan
  loop Each shuffled trial
    B->>S: Launch server
    S-->>B: READY with port
    B->>C: Launch client
    C-->>B: WINDOW_START
    B->>S: sample START
    S-->>B: START counters and process metrics
    C-->>B: WINDOW_END
    B->>S: sample END
    S-->>B: END counters and process metrics
    C-->>B: RESULT and exit
    B->>S: stop
    S-->>B: STOPPED and exit
    B->>F: Save boundaries, summary and report
  end
```

The runner controls child JVMs through process pipes; application traffic between client and server uses TCP. Server samples follow the client window events, so the two measurement intervals are separate. Primary throughput uses the server's byte delta and elapsed time. An optional overload check runs after the trial matrix.

## Why there are several different synchronization mechanisms

| Mechanism | Protects |
| --- | --- |
| Shared `synchronized` counter monitor | Atomic counter updates and snapshots in one comparison mode |
| `LongAdder` internal cells | Scalable updates, with approximate running snapshots |
| Entry monitor | Worker start versus expiry, activity checks, and per-connection state |
| Registry lifecycle monitor | Moving active entries into history and taking consistent membership snapshots |
| `ThreadPoolExecutor` queue | Fixed processing/waiting capacity |
| Client semaphore | Maximum outstanding requests on one connection |
| Client concurrent queue | Publishing request metadata from writer to reply reader |

The per-entry monitor is not a global lock: traffic on different connections updates different entries. The registry lifecycle monitor is used for lifecycle changes and inspection, not per-chunk processing. Neither monitor is held during socket I/O.

## Measurement vocabulary

- **Throughput:** payload bytes received per second, excluding protocol overhead.
- **Goodput:** payload bytes belonging to successful acknowledgements per second at the client.
- **Latency:** time from publishing a request immediately before BEGIN until ACK arrives, including local buffering and queueing.
- **Pipeline depth:** requests allowed to remain unacknowledged on one connection.
- **Worker count:** concurrent connection handlers in the fixed pool.
- **Queue depth:** accepted sockets waiting for a handler, not chunks waiting to be read.
- **Ceiling:** the observed upper region of a scaling curve for a specified workload and environment. More workers do not create more CPU, memory bandwidth, or network capacity.
