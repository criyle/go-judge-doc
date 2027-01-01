# API

## REST API 接口

沙箱服务提供 REST API 接口来在受限制的环境中运行程序（默认监听于 `localhost:5050`）。

- **/run POST 在受限制的环境中运行程序（下面有例子）**
- /file GET 得到所有在文件存储中的文件 ID 到原始命名映射
- /file POST 上传一个文件到文件存储，返回一个文件 ID 用于提供给 /run 接口
- /file/:fileId GET 下载文件 ID 指定的文件
- /file/:fileId DELETE 删除文件 ID 指定的文件
- /ws /run 接口的 WebSocket 版
- /stream 运行交互式命令
- /version 得到本程序编译版本和 go 语言运行时版本
- /config 得到本程序部分运行参数，包括沙箱详细参数

## gRPC API

使用 `-enable-grpc` 开启 gRPC 监听（默认地址 `localhost:5051`，可用 `-grpc-addr` 配置）。`Executor` 服务提供 `Exec` 和 `ExecStream` 执行程序，并提供 `FileList`、`FileGet`、`FileGetStream`、`FileAdd`、`FileAddStream` 和 `FileDelete` 管理缓存文件。流式 RPC 支持交互式输入输出，第一条请求必须是执行请求。Protobuf 定义见 [`pb/`](https://github.com/criyle/go-judge/tree/master/pb)。

Docker 中常用的 `--privileged` 配置会给容器较广泛的宿主机权限，以支持嵌套沙箱。请在专用且可信的主机上运行，并通过网络策略和 `-auth-token` 保护对外开放的 REST、WebSocket 和 gRPC 接口。若 cgroup 初始化失败，服务可能回退到 rlimit/rusage 统计；此时依赖 cgroup 的限制不会生效。使用 `-no-fallback` 可让服务在启动失败时直接退出。

## REST API 接口定义

```typescript
type run = (request: Request) => []Result;

interface Cmd {
    args: string[]; // 程序命令行参数
    env?: string[]; // 程序环境变量

    // 指定 标准输入、标准输出和标准错误的文件 (null 是为了 pipe 的使用情况准备的，而且必须被 pipeMapping 的 in / out 指定)
    files?: (LocalFile | MemoryFile | PreparedFile | Collector | StreamIn | StreamOut | null)[];
    tty?: boolean; // 开启 TTY （需要保证标准输出和标准错误为同一文件）同时需要指定 TERM 环境变量 （例如 TERM=xterm）

    // 资源限制
    cpuLimit?: number;     // CPU时间限制，单位纳秒
    realCpuLimit?: number; // 已弃用：使用 clockLimit（仍然有效）
    clockLimit?: number;   // 等待时间限制，单位纳秒 （通常为 cpuLimit 两倍）
    memoryLimit?: number;  // 内存限制，单位 byte
    stackLimit?: number;   // 栈内存限制，单位 byte
    procLimit?: number;    // 线程数量限制
    cpuRateLimit?: number; // 仅 Linux，CPU 使用率限制，1000 等于单核 100%
    cpuSetLimit?: string;  // 仅 Linux，限制 CPU 使用，使用方式和 cpuset cgroup 相同 （例如，`0` 表示限制仅使用第一个核）
    strictMemoryLimit?: boolean; // deprecated: 使用 dataSegmentLimit （这个选项依然有效）
    dataSegmentLimit?: boolean; // 仅linux，开启 rlimit 堆空间限制（如果不使用cgroup默认开启）
    addressSpaceLimit?: boolean; // 仅linux，开启 rlimit 虚拟内存空间限制（非常严格，在所以申请时触发限制）

    // 在执行程序之前复制进容器的文件列表
    copyIn?: {[dst:string]:LocalFile | MemoryFile | PreparedFile | Symlink};

    // 在执行程序后从容器文件系统中复制出来的文件列表
    // 在文件名之后加入 '?' 来使文件变为可选，可选文件不存在的情况不会触发 FileError
    copyOut?: string[];
    // 和 copyOut 相同，不过文件不返回内容，而是返回一个对应文件 ID ，内容可以通过 /file/:fileId 接口下载
    copyOutCached?: string[];
    // 指定 copyOut 复制文件大小限制，单位 byte（未设置时使用服务端 -copy-out-limit，默认 256 MiB）
    copyOutMax?: number;
    // 已弃用且被忽略
    copyOutDir?: string;
    // 在文件大小超过 copyOutTruncate 之后，是否复制截断后的文件
    copyOutTruncate?: boolean;
}

interface Result {
    status: Status;
    error?: string; // 详细错误信息
    exitStatus: number; // 程序返回值
    exitOrder?: number; // 组内完成顺序，管道超限时为负数
    time: number;   // 程序运行 CPU 时间，单位纳秒
    memory: number; // 程序运行内存，单位 byte
    procPeak?: number; // 程序运行最大线程数量（需要内核版本>=6.1，且开启 cgroup v2）
    runTime: number; // 程序运行现实时间，单位纳秒
    // copyOut 和 pipeCollector 指定的文件内容
    files?: {[name:string]:string};
    // copyFileCached 指定的文件 id
    fileIds?: {[name:string]:string};
    // 文件错误详细信息
    fileError?: FileError[];
}

enum Status {
    Accepted = 'Accepted', // 正常情况
    MemoryLimitExceeded = 'Memory Limit Exceeded', // 内存超限
    TimeLimitExceeded = 'Time Limit Exceeded', // 时间超限
    OutputLimitExceeded = 'Output Limit Exceeded', // 输出超限
    IdlenessLimitExceeded = 'Idleness Limit Exceeded', // 整组交互空闲超限
    GroupCancelled = 'Group Cancelled', // 因同组其他命令管道超限而被终止
    FileError = 'File Error', // 文件错误
    NonzeroExitStatus = 'Nonzero Exit Status', // 非 0 退出值
    Signalled = 'Signalled', // 进程被信号终止
    DangerousSyscall = 'Dangerous Syscall', // 被 seccomp 拒绝
    InternalError = 'Internal Error', // 内部错误
}

interface Request {
    requestId?: string; // 给 WebSocket 使用来区分返回值的来源请求
    cmd: Cmd[];
    idleLimit?: number; // 整组交互空闲时限，单位纳秒，0 表示关闭
    pipeMapping?: PipeMap[];
}

interface LocalFile {
    src: string; // 文件绝对路径
}

interface MemoryFile {
    content: string | Buffer; // 文件内容
}

interface PreparedFile {
    fileId: string; // 文件 id
}

interface Collector {
    name: string; // copyOut 文件名
    max: number;  // 最大大小限制
    pipe?: boolean; // 通过管道收集（默认值为false文件收集）
}

interface Symlink {
    symlink: string; // 符号连接目标 (v1.6.0+)
}

interface StreamIn {
    streamIn: boolean; // 流式输入 (v1.8.1+)
}

interface StreamOut {
    streamOut: boolean; // 流式输出 (v1.8.1+)
}


interface PipeIndex {
    index: number; // cmd 的下标
    fd: number;    // cmd 的 fd
}

interface PipeMap {
    in: PipeIndex;  // 写入方，例如选手的 stdout
    out: PipeIndex; // 接收方，例如交互器的 stdin
    proxy?: boolean; // 启用代理
    name?: string;   // 写入方结果 files 中的记录名称
    max?: number;    // 最多记录的字节数，必须非负
    transferLimit?: number; // 该方向允许传输的字节数，0 表示不限
    disableZeroCopy?: boolean; // 禁用零拷贝转发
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
    name: string; // 错误文件名称
    type: FileErrorType; // 错误代码
    message?: string; // 错误信息
}

interface CancelRequest {
    cancelRequestId: string; // 取消某个正在进行中的请求
};

// WebSocket 请求
type WSRequest = Request | CancelRequest;

// WebSocket 结果
interface WSResult {
    requestId: string;
    results: Result[];
    error?: string;
}

// 流式请求 / 响应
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

## 管道限额与退出顺序 {#pipe-limits}

可通过 `GET /version` 或 `GET /config` 检查支持的功能。`pipeTransferLimit: true` 表示支持按方向限额，`exitOrder: true` 表示支持返回组内完成顺序。

每条 `pipeMapping` 从 `in` 向 `out` 单向传输。双向交互需要[两条映射](./example#bidirectional-pipes)，可分别设置限额。

- `max` 只限制代理保存到写入方 `files[name]` 的记录长度。记录写满后仍继续转发。只需记录时，设置 `proxy: true`、`name` 和 `max`。
- 省略 `transferLimit` 或设为 0 表示不限传输量。正值 N 会自动启用计数代理，即使设置了 `proxy: false`。允许恰好 N 字节。代理读到第 N+1 字节时取消整组执行，超出的字节不会被转发或记录。取消后，限额内的字节也可能未全部送达。

限额按代理实际读取量计算。接收端退出后，代理继续读取到 EOF 或超限，写入方不会仅因接收端退出就收到 `EPIPE`。如果接收端保持管道打开却停止读取，转发可能阻塞。上游排队的字节在代理恢复读取前不计入限额，程序可能先超时。

### 如何解读 exitOrder {#exit-order}

结果数组按请求中 `cmd` 的顺序排列。`exitStatus` 是进程退出码，`exitOrder` 的含义如下。

| 值 | 含义 |
| --- | --- |
| 正数 | 组内观察到的完成顺序，从 1 开始。 |
| 0 或缺省 | 顺序未知，例如进程未启动。JSON 省略零值。 |
| 负数 | 写入方触发管道超限，状态为 `Output Limit Exceeded`。用 `-exitOrder - 1` 得到 `pipeMapping` 的下标，取代该命令的完成顺序。 |

例如，`exitOrder: -2` 对应 `pipeMapping[1]`，写入方由该映射的 `in.index` 指定。因本次取消被终止的其他进程返回 `Group Cancelled`（gRPC 枚举 `GroupCancelled`），已独立退出的进程保留原状态。

## 交互空闲限制 {#idle-limit}

可在 `POST /run` 请求顶层设置 `"idleLimit": 2000000000`（2 秒，单位为纳秒）。请求须包含至少两个命令及一条管道映射。省略或设为零时关闭。参见[双向交互示例](./example#idle-example)。

非零的 `idleLimit` 至少为一个 CPU 采样周期（`-time-limit-checker-interval`，默认或设为零时为 100 毫秒）。每个命令以首次有效的 CPU 采样为起点。只有**所有命令连续空闲的观测窗口重叠满指定时长**，才会触发 ILE。进程启动到首次采样之间的时间不计入空闲时长。

启用后，通过 Linux inotify 监测原有直连或代理管道的读写，不额外持有管道端点。只有整组进程均存活、管道持续没有进展，且每个进程在整个空闲时段消耗的 CPU 时间均低于实际观测时长的 1%（阈值最小为 1 毫秒）时，才会触发空闲超限。此时取消整组，因取消而终止的进程返回 `Idleness Limit Exceeded`（ILE，gRPC 枚举 `IdlenessLimitExceeded`）。该结果无法判定哪一方应负责。

例如，采样周期和空闲时限均为 100 毫秒，两个命令从启动起就一直阻塞。如果两者都在第 100、200 毫秒采样，第 200 毫秒即可触发 ILE。如果第二个命令每次晚 1 毫秒采样，到第 201 毫秒时共同观测时长只有 99 毫秒，要等到下一轮收齐样本的第 301 毫秒才能触发 ILE。较短的实际运行时间限制可能先触发。任一命令退出后停止空闲检测。

如能读取 cgroup v2 的 `cpu.pressure`，空闲时长会扣除可运行线程等待 CPU 调度的时间。缺少此统计时，持续计算但分到的 CPU 时间过少的程序可能被判为空闲。后台线程的 CPU 消耗也计入阈值，即使主线程已阻塞，程序仍可能达到时间上限。

服务端仅在能同时观测 CPU 用量和管道活动时判定空闲。Windows、macOS 等暂不支持的环境仍按原有 CPU、实际运行时间和管道传输量限制执行有效请求，客户端无需探测或重试。所有环境均拒绝非法参数。

## WebSocket 批量请求

在 `/ws` 上为每个请求指定非空的 `requestId`。同一连接最多允许 128 个未完成的请求。超过上限时，新请求会收到带有该 ID 的错误响应，仍可用 `cancelRequestId` 取消已有请求。收到原请求的响应后再复用其 ID。连接断开时，服务端会取消该连接上的任务。

## WebSocket 流接口

WebSocket 流接口是用于运行一个程序，同时和它的输入输出进行交互。所有的消息都应该使用 WebSocket 的 binary 格式来发送来避免兼容性问题。

发送类型 4 的取消帧后，请保持连接并继续读取，直到收到类型 1 的最终响应。若直接断开连接，服务端会取消执行，客户端无法再接收结果。

```text
+--------+--------+---...
| 类型   | 载荷 ...
+--------|--------+---...
请求:
请求类型 = 
  1 - 运行请求 (载荷 = JSON 编码的请求体)
  2 - 设置终端窗口大小 (载荷 = JSON 编码的请求体)
  3 - 输入 (载荷 = 1 字节 (4 位的 命令下标 + 4 位的 文件描述符) + 输入内容)
  4 - 取消 (没有载荷)

响应:
响应类型 = 
  1 - 运行结果 (载荷 = JSON 编码的运行结果)
  2 - 输出 (载荷 = 1 字节 (4 位的 命令下标 + 4 位的 文件描述符) + 输入内容)
```

任何的不完整，或者不合法的消息会被认为是错误，并终止运行。

## Prometheus 监控接口

在启用 `-enable-metrics` 时，默认在 `localhost:5052` 提供基于 `prometheus` 的监控接口，提供沙箱服务的关键指标监控。监控的指标包括：

- 工作协程运行数量，工作队列长度，容器使用
- 运行结果的 CPU、内存使用
- 程序以及容器的 CPU、内存使用
- 缓存文件系统的使用

使用 [Prometheus](https://prometheus.io) 采集监控指标之后，标准监控大屏可以使用 [Grafana 模版](https://grafana.com/grafana/dashboards/23188-sandbox/) 下载使用。

## 客户端设计建议

尽管沙箱服务设计之初是无状态服务，但是缓存的引入使得服务具有了状态。为了避免缓存泄漏，客户端需要仔细的管理好缓存。

客户端 SDK 应当提供一个机制来创建一个代表当前任务的数据结构，可以称为 `context`、`arena`、`task` 等。它的行为类似于常规客户端，但会记录所有由 `run` 命令缓存的文件。该结构应具有清理功能，如 `clean`、`close`、`shutdown`、`destroy` 等，以安全删除与该结构相关的所有文件。此外，该结构还可以提供创建子结构的功能，由父结构跟踪，以确保每个文件都被正确跟踪。在这种情况下，当子结构完成其工作时，可以清理缓存以提前释放资源。

```mermaid
flowchart LR
id1([根]) --> id2[[缓存的编译文件]]
id1 --> id3([测试任务 1])
id3 --> id4[[缓存的测试输出]]
id1 --> id5([测试任务 2])
id5 --> id6[[缓存的测试输出]]
id1 --> id7([测试任务 x])
```
