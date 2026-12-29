# Configurations

## Command Line Arguments

When go-judge runs as PID 1, the HTTP, gRPC and monitoring addresses default to `:5050`, `:5051` and `:5052`, and `-release` defaults to true. The gRPC and monitoring endpoints still require explicit activation.

### Server

- Set the HTTP, gRPC and monitoring addresses with `-http-addr`, `-grpc-addr` and `-monitor-addr`. When the process ID is not 1, these default to `localhost:5050`, `localhost:5051` and `localhost:5052`.
- `-enable-grpc` enables the gRPC server. `-grpc-msg-size` sets the gRPC message size limit (default 64 MiB).
- `-auth-token` enables bearer authentication for REST and gRPC. Authentication is disabled by default.
- `-silent` disables logging. `-release` enables production logging.
- `-enable-debug` exposes `/debug/pprof/` and `-enable-metrics` exposes Prometheus metrics at `/metrics`. The monitoring server starts when either flag is enabled. Outside release mode, `-enable-debug` also enables debug logging.
- `-version` prints the version and exits.

### Sandbox

- Parallelism defaults to the CPU count. Set `-parallelism` to a positive integer. If you specify `-cpuset`, the number of CPU sets determines parallelism and `-parallelism` is ignored.
- The default file store is in memory, local cache can be specified with `-dir` flag.
- The default CGroup prefix is `gojudge`, Can be specified with `-cgroup-prefix` flag.
- `-src-prefix` to restrict `src` copyIn path split by comma (need to be absolute path) (example: `/bin,/usr`)
- `-time-limit-checker-interval` sets the interval between time limit checks. The default is `100ms`. Zero selects the default. Negative values are invalid.
- `-output-limit` specifies size limit of POSIX rlimit of output (default 256MiB)
- `-extra-memory-limit` specifies the additional memory limit to check memory limit exceeded (default 16KiB)
- `-copy-out-limit` specifies the default file copy out max (default 256MiB)
- `-open-file-limit` specifies the max number of open files (default 256)
- `-cpuset` specifies `cpuset.cpus` cgroup for each container (Linux only).
  - For example, `-cpuset 0,2,4,8` will restrict parallelism of `4` and concurrent requests are assigning individual `cpuset` via cgroup.
- `-container-cred-start` specifies container `setuid` / `setgid` credential start point (default: 0 (disabled)) (Linux only)
  - for example, by default container 0 will run with 10001 uid & gid and container 1 will run with 10002 uid & gid...
- `-enable-cpu-rate` enabled `cpu` cgroup to control cpu rate using cfs_quota & cfs_period control (Linux only)
  - `-cpu-cfs-period` specifies cfs_period if cpu rate is enabled (default 100ms) (valid value: \[1ms, 1s\])
- Linux uses the embedded Moby seccomp profile by default. `-seccomp-conf` loads a custom filter; `-no-seccomp` disables seccomp (for troubleshooting or benchmarking only).
  - for example, by `strace -c prog` to get all `syscall` needed and restrict to that sub set
  - however, the `syscall` count in one platform(e.g. x86_64) is not suitable for all platform, so this option is not recommended
  - A denied system call normally results in the status `Dangerous Syscall`.
- `-pre-fork` sets the number of containers to create at startup (default 1).
- `-tmp-fs-param` specifies the tmpfs parameter for `/w` and `/tmp` when using default mounting (Linux only)
- `-file-timeout` is disabled by default. With `-file-timeout 30m`, the next cleanup after 30 minutes of inactivity removes the cached file. Reading or registering the file again restarts the timer.
- `-mount-conf` specifies detailed mount configuration, please refer `mount.yaml` as a reference (Linux only)
- `-container-init-path` specifies path to `cinit` (do not use, debug only) (Linux only)
- `-no-fallback` exit the program if creating cgroup failed and trying to fallback to rlimit / rusage mode (Linux only)
- `-net-share` shares the host network namespace with sandbox processes (Linux only; use only when required).

## Environment Variables

Command-line flags override non-empty `ES_*` environment variables, which override defaults. For example, `-http-addr` overrides `ES_HTTP_ADDR`. Run `go-judge --help` to list all flags and environment variable names.

To get the environment variable name, drop the leading dash, convert the flag name to uppercase, replace each remaining dash with an underscore and add the `ES_` prefix. For example, `-grpc-msg-size` maps to `ES_GRPC_MSG_SIZE`. Empty variables are ignored. The server parses environment variables first, so an invalid value prevents startup even when a flag would override it.

The Go runtime reads [`GOMEMLIMIT`](./design.md#memory-usage) directly, without the `ES_` prefix. This optional variable sets a soft limit on memory managed by the Go runtime in the controller.

When upgrading, remove the obsolete `-force-gc-target` and `-force-gc-interval` flags from your startup command and remove the corresponding `ES_FORCE_GC_TARGET` and `ES_FORCE_GC_INTERVAL` environment variables. The old heap threshold triggered collection and should not be reused as a memory budget.
