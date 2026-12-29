# 安装

## Github Release

从 [release page](https://github.com/criyle/go-judge/releases) 下载对应架构和操作系统的版本运行。

## Docker

```sh
docker run -it --privileged --shm-size=256m -p 127.0.0.1:5050:5050 criyle/go-judge
```

此示例将端口发布到宿主机的回环地址。`--privileged` 用于嵌套沙箱，会授予容器较高的宿主机权限。如需远程访问，请限制来源地址，启用 `-auth-token` 鉴权并使用加密连接。

也可以通过以下方式构建自己的镜像

```Dockerfile
FROM criyle/go-judge:latest AS go-judge 
FROM debian:latest
# 安装需要的编译器
RUN apt ...
WORKDIR /opt
COPY --from=go-judge /opt/go-judge /opt/mount.yaml /opt/
EXPOSE 5050/tcp 5051/tcp 5052/tcp
ENTRYPOINT ["./go-judge"]
```

## Nix

如果安装了 `nix` 可以从 [nixpkgs](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=go-judge) 安装  `go-judge`。

```sh
nix-env -iA nixpkgs.go-judge
```

