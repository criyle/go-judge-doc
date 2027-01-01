# API

## REST API

A REST service to run program in restricted environment (Listening on `localhost:5050` by default).

- **/run POST execute program in the restricted environment (examples below)**
- /file GET list all cached file id to original name map
- /file POST prepare a file in the go judge (in memory), returns fileId (can be referenced in /run parameter)
- /file/:fileId GET downloads file from go judge (in memory), returns file content
- /file/:fileId DELETE delete file specified by fileId
- /ws WebSocket for /run
- /stream WebSocket for stream run
- /version gets the build git version together with runtime information (Go version, OS, platform)
- /config gets some configuration (e.g. `fileStorePath`, `runnerConfig`) together with some supported features

## gRPC API

Enable the gRPC listener with `-enable-grpc` (default address `localhost:5051`, configurable with `-grpc-addr`). The `Executor` service provides `Exec` and `ExecStream` for execution, plus `FileList`, `FileGet`, `FileGetStream`, `FileAdd`, `FileAddStream`, and `FileDelete` for cached files. The streaming RPC supports interactive input and output; its first request is the execution request. The protobuf definitions are in [`pb/`](https://github.com/criyle/go-judge/tree/master/pb).

When deploying in Docker, note that the documented `--privileged` setup gives the container broad host-level privileges to support nested sandboxing. Run it on a dedicated, trusted host and protect any network-exposed REST, WebSocket, and gRPC endpoints with network controls and `-auth-token`. If cgroup setup fails, the service can fall back to rlimit/rusage accounting; in that mode cgroup-specific limits are not effective. Use `-no-fallback` to make startup fail instead.

## REST API Interface

```typescript
type run = (request: Request) => []Result;

interface Cmd {
    args: string[]; // command line argument
    env?: string[]; // environment

    // specifies file input / pipe collector for program file descriptors (null is reserved for pipe mapping and must be filled by in / out)
    files?: (LocalFile | MemoryFile | PreparedFile | Collector | StreamIn | StreamOut | null)[];
    tty?: boolean; // enables tty on the input and output pipes (should have just one input & one output)
    // Notice: must have TERM environment variables (e.g. TERM=xterm)

    // limitations
    cpuLimit?: number;     // ns
    realCpuLimit?: number; // deprecated: use clock limit instead (still working)
    clockLimit?: number;   // ns
    memoryLimit?: number;  // byte
    stackLimit?: number;   // byte (N/A on windows, macOS cannot set over 32M)
    procLimit?: number;
    cpuRateLimit?: number; // limit cpu usage (1000 equals 1 cpu)
    cpuSetLimit?: string; // Linux only: set the cpuSet for cgroup
    strictMemoryLimit?: boolean; // deprecated: use dataSegmentLimit instead (still working)
    dataSegmentLimit?: boolean; // Linux only: use (+ rlimit_data limit) enable by default if cgroup not enabled
    addressSpaceLimit?: boolean; // Linux only: use (+ rlimit_address_space limit) 

    // copy the correspond file to the container dst path
    copyIn?: {[dst:string]:LocalFile | MemoryFile | PreparedFile | Symlink};

    // copy out specifies files need to be copied out from the container after execution
    // append '?' after file name will make the file optional and do not cause FileError when missing
    copyOut?: string[];
    // similar to copyOut but stores file in go judge and returns fileId, later download through /file/:fileId
    copyOutCached?: string[];
    // deprecated and ignored
    copyOutDir?: string;
    // specifies the max file size to copy out
    copyOutMax?: number; // byte; defaults to the server's -copy-out-limit (256 MiB by default)
    // Whether to truncate file copyOut when exceed copyOutMax
    copyOutTruncate?: boolean;
}

interface Result {
    status: Status;
    error?: string; // potential system error message
    exitStatus: number;
    exitOrder?: number; // completion order within the group, negative on pipe overflow
    time: number;   // ns (cgroup recorded time)
    memory: number; // byte
    runTime: number; // ns (wall clock time)
    procPeak?: number; // peak number of process (cgroup v2, kernel >= 6.1)
    // copyFile name -> content
    files?: {[name:string]:string};
    // copyFileCached name -> fileId
    fileIds?: {[name:string]:string};
    // fileError contains detailed file errors
    fileError?: FileError[];
}

enum Status {
    Accepted = 'Accepted', // normal
    MemoryLimitExceeded = 'Memory Limit Exceeded', // mle
    TimeLimitExceeded = 'Time Limit Exceeded', // tle
    OutputLimitExceeded = 'Output Limit Exceeded', // ole
    IdlenessLimitExceeded = 'Idleness Limit Exceeded', // group idle limit exceeded
    GroupCancelled = 'Group Cancelled', // killed because another command exceeded a pipe limit
    FileError = 'File Error', // fe
    NonzeroExitStatus = 'Nonzero Exit Status',
    Signalled = 'Signalled',
    DangerousSyscall = 'Dangerous Syscall', // denied by seccomp
    InternalError = 'Internal Error', // system error
}

interface Request {
    requestId?: string; // for WebSocket requests
    cmd: Cmd[];
    idleLimit?: number; // group idle limit in nanoseconds, 0 to disable
    pipeMapping?: PipeMap[];
}

interface LocalFile {
    src: string; // absolute path for the file
}

interface MemoryFile {
    content: string | Buffer; // file contents
}

interface PreparedFile {
    fileId: string; // fileId defines file uploaded by /file
}

interface Collector {
    name: string; // file name in copyOut
    max: number;  // maximum bytes to collect from pipe
    pipe?: boolean; // collect over pipe or not (default false)
}

interface Symlink {
    symlink: string; // symlink destination (v1.6.0+)
}

interface StreamIn {
    streamIn: boolean; // stream input (v1.8.1+)
}

interface StreamOut {
    streamOut: boolean; // stream output (v1.8.1+)
}

interface PipeIndex {
    index: number; // the index of cmd
    fd: number;    // the fd number of cmd
}

interface PipeMap {
    in: PipeIndex;  // writer, e.g. the contestant's stdout
    out: PipeIndex; // reader, e.g. the interactor's stdin
    proxy?: boolean; // enable forwarding through a proxy
    name?: string;   // recording key in the writer's files
    max?: number;    // nonnegative recording size in bytes
    transferLimit?: number; // byte limit for this direction, 0 for unlimited
    disableZeroCopy?: boolean; // disable zero-copy forwarding
}

enum FileErrorType {
    CopyInOpenFile = 'CopyInOpenFile',
    CopyInCreateFile = 'CopyInCreateFile',
    CopyInCopyContent = 'CopyInCopyContent',
    CopyOutOpen = 'CopyOutOpen',
    CopyOutNotRegularFile = 'CopyOutNotRegularFile',
    CopyOutSizeExceeded = 'CopyOutSizeExceeded',
    CopyOutCreateFile = 'CopyOutCreateFile',
    CopyOutCopyContent = 'CopyOutCopyContent',
    CollectSizeExceeded = 'CollectSizeExceeded',
}

interface FileError {
    name: string; // error file name
    type: FileErrorType; // type
    message?: string; // detailed message
}

interface CancelRequest {
    cancelRequestId: string;
};

// WebSocket request
type WSRequest = Request | CancelRequest;

// WebSocket results
interface WSResult {
    requestId: string;
    results: Result[];
    error?: string;
}

// Stream request & responses
interface Resize {
    index: number;
    fd: number;
    rows: number;
    cols: number;
    x: number;
    y: number;
}

interface Input {
    index: number;
    fd: number;
    content: Buffer;
}

interface Output {
    index: number;
    fd: number;
    content: Buffer;
}
```

## Pipe limits and exit order {#pipe-limits}

Check `GET /version` or `GET /config` for feature support. The flags `pipeTransferLimit: true` and `exitOrder: true` indicate support for per-direction limits and group completion order, respectively.

Each `pipeMapping` entry sends data from `in` to `out`. Use [two mappings](./example#bidirectional-pipes) for a two-way exchange and set each limit independently.

- `max` caps the recording saved in the writer's `files[name]`. Forwarding continues when the recording fills up. To record without limiting traffic, set `proxy: true`, `name` and `max`.
- Omit `transferLimit` or set it to 0 for unlimited traffic. A positive limit N enables a counting proxy even with `proxy: false`. Exactly N bytes are allowed. Reading byte N+1 cancels the group. The proxy never forwards or records the excess byte. Cancellation can interrupt delivery of the allowed prefix.

The proxy counts bytes it reads. After the reader exits, the proxy keeps reading until EOF or overflow, so the reader's exit alone does not cause `EPIPE` for the writer. If the reader keeps the pipe open but stops reading, forwarding can block. Bytes queued upstream do not count until the proxy resumes reading. A timeout may occur first.

### Interpreting exitOrder {#exit-order}

Results follow the order of `cmd` in the request. The process exit code is in `exitStatus`. Interpret `exitOrder` as follows.

| Value | Meaning |
| --- | --- |
| Positive | Observed completion order within the group, starting at 1. |
| Zero or absent | Unknown order, for example if the process never started. JSON omits zero values. |
| Negative | The writer exceeded a pipe limit and received `Output Limit Exceeded`. Decode the mapping index as `-exitOrder - 1`. This replaces the writer's completion order. |

For example, `exitOrder: -2` identifies `pipeMapping[1]`. Its `in.index` identifies the writer. Other processes killed by this cancellation receive `Group Cancelled` (gRPC enum `GroupCancelled`). Processes that exited independently keep their own status.

## Interaction idle limit {#idle-limit}

A `POST /run` request with at least two commands and a pipe mapping can set a top-level `"idleLimit": 2000000000` (two seconds in nanoseconds). Zero or omission disables the check. See the [two-way interaction example](./example#idle-example).

A positive `idleLimit` must be at least one CPU sampling interval (`-time-limit-checker-interval`, 100 ms by default or when set to zero). The first valid CPU sample for each command establishes its baseline. The limit measures the minimum continuous idle time **observed in common by all commands**. It does not start at process launch.

Linux inotify observes traffic on the original direct or proxied pipes without holding either endpoint open. The group is idle when all commands are still running, no pipe makes progress for the idle limit, and each command uses less CPU time than 1% of its observed interval (minimum threshold of 1 ms). Commands killed by the resulting group cancellation report `Idleness Limit Exceeded` (ILE, gRPC enum `IdlenessLimitExceeded`). The result does not assign blame to either endpoint.

For example, with both intervals set to 100 ms, two blocked commands sampled at 100 and 200 ms can trigger ILE at 200 ms. If the second command samples 1 ms later, the observed windows overlap for only 99 ms at 201 ms. The next complete round can trigger ILE at 301 ms. A shorter wall-clock limit may fire first. Idle checks stop when any command exits.

When cgroup v2 `cpu.pressure` is available, idle time excludes time spent waiting for CPU by runnable tasks. Without it, a CPU-starved program can appear idle. Background threads also count toward the CPU threshold and may keep a program active even when its main thread is blocked.

The server checks for idleness only when it can observe both CPU usage and pipe activity. On unsupported backends, including Windows and macOS, valid requests still run with their usual CPU, wall-clock and pipe transfer limits. Clients need no capability check or retry. Invalid parameters are rejected on every backend.

## WebSocket batch requests

Give each request on `/ws` a nonempty `requestId`. A connection supports up to 128 outstanding requests. Additional requests receive an error with their ID. You can still cancel existing requests with `cancelRequestId`. Wait for the original response before reusing its ID. Disconnecting cancels the jobs on that connection.

## WebSocket Stream Interface

Websocket stream interface is used to run command interactively with inputs and outputs pumping from the command. All message is transmitted in binary format for maximum compatibility.

After sending a type 4 cancel frame, keep reading until the type 1 final response arrives. Disconnecting cancels execution and prevents delivery of the result.

```text
+--------+--------+---...
| type   | payload ...
+--------|--------+---...
request:
type = 
  1 - request (payload = JSON encoded request)
  2 - resize (payload = JSON encoded resize request)
  3 - input (payload = 1 byte (4-bit index + 4-bit fd), followed by content)
  4 - cancel (no payload)

response:
type = 
  1 - response (payload = JSON encoded response)
  2 - output (payload = 1 byte (4-bit index + 4-bit fd), followed by content)
```

Any incomplete / invalid message will be treated as error.

## Prometheus Monitor API

When monitor endpoint enabled by `-enable-metrics` command line argument, key metrics will be provided in `prometheus` format at `localhost:5052` by default. Including

- Worker goroutine count, worker queue length, container count
- CPU, Memory usage of execution result
- CPU, Memory usage of container and controller
- Usage of cache file system

After collecting metrics via [Prometheus](https://prometheus.io), you may utilize [this Grafana template](https://grafana.com/grafana/dashboards/23188-sandbox/) for dashboard monitoring.

## Client Implementation Suggestion

Although the sandbox is designed to be stateless, the existence of cached file make it stateful. Thus, the client library should take care the cache file to avoid leakage, which is bad since it will remain in the memory / swap.

The client library could provide a structure to group the requests like `context`, `arena`, `task`, etc., which behaves like regular client but records all the files cached by the `run` command. And the structure should have a clean-up function like `clean`, `close`, `shutdown`, `destroy`, etc. to safely delete all the files related to the structure. Also, the structure could provide functionality to create child structure that tracked by the parent structure to ensure every file is being tracked correctly. In this case, when child structure finishes its work, it can clean up the cache to release the resource earlier.

```mermaid
flowchart LR
id1([root]) --> id2[[cached compiled files]]
id1 --> id3([test case 1])
id3 --> id4[[cached test outputs]]
id1 --> id5([test case 2])
id5 --> id6[[cached test outputs]]
id1 --> id7([test case x])
```
