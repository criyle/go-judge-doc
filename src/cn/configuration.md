# 配置

## 命令行参数

当 go-judge 以 PID 1 运行时，HTTP、gRPC 和监控的默认监听地址分别为 `:5050`、`:5051` 和 `:5052`，并默认启用 `-release`。gRPC 和监控仍需显式开启。

服务相关:

- 使用 `-http-addr`、`-grpc-addr` 和 `-monitor-addr` 指定监听地址。进程 PID 不为 1 时，默认值分别为 `localhost:5050`、`localhost:5051` 和 `localhost:5052`。
- 使用 `-enable-grpc` 开启 gRPC 服务。`-grpc-msg-size` 指定 gRPC 消息大小限制（默认 64 MiB）。
- 使用 `-auth-token` 为 REST 和 gRPC 开启令牌鉴权。默认不启用鉴权。
- 使用 `-silent` 关闭日志，或使用 `-release` 启用生产环境日志格式。
- 使用 `-enable-debug` 开启 `/debug/pprof/`，使用 `-enable-metrics` 开启 Prometheus 的 `/metrics`。任意一项开启时，服务才会监听监控地址。`-enable-debug` 也会在非生产模式下启用调试日志。
- 使用 `-version` 打印版本并退出。

沙箱相关:

- 默认并行数为 CPU 数量。`-parallelism` 必须为正数。指定 `-cpuset` 时，并行数由 CPU 集合的数量决定，忽略 `-parallelism`。
- 默认文件存储在内存里，使用 `-dir` 指定本地目录为文件存储
- 默认 cgroup 的前缀为 `gojudge` ，使用 `-cgroup-prefix` 指定
- 默认没有磁盘文件复制限制，使用 `-src-prefix` 限制 copyIn 操作文件目录前缀，使用逗号 `,` 分隔（需要绝对路径）（例如：`/bin,/usr`）
- 使用 `-time-limit-checker-interval` 设置时间限制检查间隔。默认值为 `100ms`，设为 `0` 时使用默认值，不接受负数。
- 默认最大输出限制为 `256MiB`，使用 `-output-limit` 指定
- 默认最大打开文件描述符为 `256`，使用 `-open-file-limit` 指定
- 默认最大额外内存使用为 `16KiB` ，使用 `-extra-memory-limit` 指定
- 默认最大 `copyOut` 文件大小为 `256MiB` ，使用 `-copy-out-limit` 指定
- 使用 `-cpuset` 指定 `cpuset.cpus` （仅 Linux）
  - 例如，使用 `-cpuset 0,2,4,8` 会限制 `-parallelism 4`，而且并行的请求会使用该列表中不同的 `cpuset`
- 默认容器用户开始区间为 0（不启用） 使用 `-container-cred-start` 指定（仅 Linux）
  - 举例，默认情况下第 0 个容器使用 10001 作为容器用户。第 1 个容器使用 10002 作为容器用户，以此类推
- 使用 `-enable-cpu-rate` 开启 `cpu` cgroup 来启用 `cpuRate` 控制（仅 Linux）
  - 使用 `-cpu-cfs-period` 指定 cfs_period if cpu rate is enabled (default 100ms) (valid value: \[1ms, 1s\])
- Linux 默认使用内置的 Moby seccomp 过滤器。使用 `-seccomp-conf` 加载自定义过滤器；`-no-seccomp` 可关闭 seccomp（仅建议用于排查问题或性能测试）
- 使用 `-pre-fork` 指定启动时创建的容器数量（默认 1）
- 使用 `-tmp-fs-param` 指定容器内 `tmpfs` 的挂载参数（仅 Linux）
- `-file-timeout` 默认关闭。设为 `30m` 时，缓存文件在连续 30 分钟未被访问后，下一次定期清理时删除。读取或重新登记文件会重新计时。
- 使用 `-mount-conf` 指定沙箱文件系统挂载细节，详细请参见 `mount.yaml` (仅 Linux)
- 使用 `-container-init-path` 指定 `cinit` 路径 (请不要使用，仅 debug) (仅 Linux)
- 使用 `-no-fallback` 在创建 `cgroup` 失败退出程序，而不是自动会退到 `rlimit` / `rusage` 模式 (仅 Linux)
- 使用 `-net-share` 与沙箱进程共享宿主机网络命名空间（仅 Linux；仅在必要时启用）

## 环境变量

配置优先级从高到低为命令行参数、非空的 `ES_*` 环境变量、默认值。例如，`-http-addr` 会覆盖 `ES_HTTP_ADDR`。运行 `go-judge --help` 可查看全部参数和环境变量名。

环境变量名由参数名去掉开头的 `-`，转成大写，将其余 `-` 换成 `_`，再加上 `ES_` 前缀得到。例如，`-grpc-msg-size` 对应 `ES_GRPC_MSG_SIZE`。空环境变量会被忽略。程序先解析环境变量，因此即使命令行提供了覆盖值，格式错误的环境变量仍会导致启动失败。

Go 运行时直接读取 [`GOMEMLIMIT`](./design.md#内存使用)，无需添加 `ES_` 前缀。此变量可选，仅对控制进程中由 Go 运行时管理的内存设置软限制。

升级时，请从启动命令中移除已取消的 `-force-gc-target` 和 `-force-gc-interval`，并删除对应的环境变量 `ES_FORCE_GC_TARGET` 和 `ES_FORCE_GC_INTERVAL`。旧的堆大小阈值用于触发回收，不能直接用作内存预算。
