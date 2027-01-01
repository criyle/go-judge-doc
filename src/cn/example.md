# 示例

请使用 postman 或其他 REST API 调试工具向 `http://localhost:5050/run` 发送请求

## 单个c++文件编译运行

这个例子需要安装 `g++`。如果在 docker 环境中运行，请在容器中（`docker exec -it go-judge /bin/bash`）执行 `apt update && apt install g++`

需要注意，在生产环境中 `copyOutCached` 产生的文件在使用完之后需要使用（`DELETE /file/:id`）删除避免内存泄露

### 编译请求

```json
{
    "cmd": [{
        "args": ["/usr/bin/g++", "a.cc", "-o", "a"],
        "env": ["PATH=/usr/bin:/bin"],
        "files": [{
            "content": ""
        }, {
            "name": "stdout",
            "max": 10240
        }, {
            "name": "stderr",
            "max": 10240
        }],
        "cpuLimit": 10000000000,
        "memoryLimit": 104857600,
        "procLimit": 50,
        "copyIn": {
            "a.cc": {
                "content": "#include <iostream>\nusing namespace std;\nint main() {\nint a, b;\ncin >> a >> b;\ncout << a + b << endl;\n}"
            }
        },
        "copyOut": ["stdout", "stderr"],
        "copyOutCached": ["a"]
    }]
}
```

```json
[
    {
        "status": "Accepted",
        "exitStatus": 0,
        "time": 303225231,
        "memory": 32243712,
        "runTime": 524177700,
        "files": {
            "stderr": "",
            "stdout": ""
        },
        "fileIds": {
            "a": "5LWIZAA45JHX4Y4Z" // 需要保存编译的二进制文件 id
        }
    }
]
```

### 运行请求

```json
{
    "cmd": [{
        "args": ["a"],
        "env": ["PATH=/usr/bin:/bin"],
        "files": [{
            "content": "1 1"
        }, {
            "name": "stdout",
            "max": 10240
        }, {
            "name": "stderr",
            "max": 10240
        }],
        "cpuLimit": 10000000000,
        "memoryLimit": 104857600,
        "procLimit": 50,
        "copyIn": {
            "a": {
                "fileId": "5LWIZAA45JHX4Y4Z" // 这个缓存文件的 ID 来自上一个请求返回的 fileIds
            }
        }
    }]
}
```

```json
[
    {
        "status": "Accepted",
        "exitStatus": 0,
        "time": 1173000,
        "memory": 10637312,
        "runTime": 1100200,
        "files": {
            "stderr": "",
            "stdout": "2\n"
        }
    }
]
```

运行完成后，请调用 `DELETE /file/:id` 删除编译的二进制文件，避免缓存泄漏。

## 多个程序（例如交互题）

```json
{
    "cmd": [{
        "args": ["/bin/cat", "1"],
        "env": ["PATH=/usr/bin:/bin"],
        "files": [{
            "content": ""
        }, null, {
            "name": "stderr",
            "max": 10240
        }],
        "cpuLimit": 1000000000,
        "memoryLimit": 1048576,
        "procLimit": 50,
        "copyIn": {
            "1": { "content": "TEST 1" }
        },
        "copyOut": ["stderr"]
    },
    {
        "args": ["/bin/cat"],
        "env": ["PATH=/usr/bin:/bin"],
        "files": [null, {
            "name": "stdout",
            "max": 10240
        }, {
            "name": "stderr",
            "max": 10240
        }],
        "cpuLimit": 1000000000,
        "memoryLimit": 1048576,
        "procLimit": 50,
        "copyOut": ["stdout", "stderr"]
    }],
    "pipeMapping": [{
        "in" : {"index": 0, "fd": 1 },
        "out" : {"index": 1, "fd" : 0 }
    }]
}
```

```json
[
    {
        "status": "Accepted",
        "exitStatus": 0,
        "time": 1545123,
        "memory": 253952,
        "runTime": 4148800,
        "files": {
            "stderr": ""
        },
        "fileIds": {}
    },
    {
        "status": "Accepted",
        "exitStatus": 0,
        "time": 1501463,
        "memory": 253952,
        "runTime": 5897700,
        "files": {
            "stderr": "",
            "stdout": "TEST 1"
        },
        "fileIds": {}
    }
]
```

## 双向交互的独立限额 {#bidirectional-pipes}

确认 `/version` 返回 `pipeTransferLimit: true` 后，将下面的请求发送到 `POST /run`。命令 0 最多发送 64 KiB 的询问，命令 1 最多返回 1 MiB 的回复。两个命令的标准输入和标准输出都由管道连接，因此对应的 `files` 项设为 `null`。

```json
{
    "cmd": [
        {
            "args": ["/bin/sh", "-c", "echo ping; read -r reply && test \"$reply\" = pong"],
            "files": [null, null, {"name": "stderr", "max": 1024}],
            "cpuLimit": 1000000000,
            "memoryLimit": 67108864,
            "procLimit": 4
        },
        {
            "args": ["/bin/sh", "-c", "read -r query && test \"$query\" = ping && echo pong"],
            "files": [null, null, {"name": "stderr", "max": 1024}],
            "cpuLimit": 1000000000,
            "memoryLimit": 67108864,
            "procLimit": 4
        }
    ],
    "pipeMapping": [
        {
            "in": {"index": 0, "fd": 1},
            "out": {"index": 1, "fd": 0},
            "transferLimit": 65536,
            "name": "queries",
            "max": 4
        },
        {
            "in": {"index": 1, "fd": 1},
            "out": {"index": 0, "fd": 0},
            "transferLimit": 1048576
        }
    ]
}
```

两个命令都应返回 `Accepted`。如果命令 1 先结束，返回数组中两项的 `exitOrder` 依次为 2 和 1。每条消息含换行符，共 5 字节。交互器收到完整的 `ping\n`，而 `results[0].files.queries` 只记录前 4 字节 `ping`。

把第一条映射的 `transferLimit` 改成 4，换行符就会触发超限。写入方返回 `Output Limit Exceeded` 和 `exitOrder: -1`。恢复第一条映射的限额，再把第二条的限额改成 4，超限方则是命令 1，`exitOrder` 为 `-2`。对端可能在取消生效前就因读到 EOF 而退出。详见[管道限额与退出顺序](./api#pipe-limits)。

### 等待对方输入时的空闲超限 {#idle-example}

如果选手程序没有刷新输出，交互双方可能都在等待对方发送数据。要用上面的请求模拟这种情况，在请求顶层添加 `"idleLimit": 2000000000`，为两个命令分别设置 `"clockLimit": 5000000000`，并把命令 0 的 `args` 改为 `["/bin/sh", "-c", "read -r reply"]`。保留命令 1 和两条管道映射不变。

两个命令都会阻塞在读取操作上。在支持[交互空闲限制](./api#idle-limit)的 Linux 环境中，共同空闲满 2 秒后，服务端取消整组执行。两个命令都应返回 `Idleness Limit Exceeded`。

感谢 [PushyTao](https://github.com/PushyTao) 在 [go-judge #206](https://github.com/criyle/go-judge/pull/206) 中贡献按方向限制管道传输量的功能，并在 [go-judge #205](https://github.com/criyle/go-judge/pull/205) 中提供交互空闲限制的实现与说明。

## 开启 CPURate 限制的死循环

```json
{
    "cmd": [{
    "args": ["/usr/bin/python3", "1.py"],
    "env": ["PATH=/usr/bin:/bin"],
    "files": [{"content": ""}, {"name": "stdout","max": 10240}, {"name": "stderr","max": 10240}],
    "cpuLimit": 3000000000,
    "clockLimit": 4000000000,
    "memoryLimit": 104857600,
    "procLimit": 50,
    "cpuRateLimit": 100,
    "copyIn": {
        "1.py": {
            "content": "while True:\n    pass"
        }
    }}]
}
```

```json
[
    {
        "status": "Time Limit Exceeded",
        "exitStatus": 9,
        "time": 414803599,
        "memory": 3657728,
        "runTime": 4046054900,
        "files": {
            "stderr": "",
            "stdout": ""
        }
    }
]
```
