# Install

## Github Release

Download compiled executable for your platform and operating system on the [release page](https://github.com/criyle/go-judge/releases).

## Docker

```sh
docker run -it --privileged --shm-size=256m -p 127.0.0.1:5050:5050 criyle/go-judge
```

This example publishes the port on the host loopback address. The `--privileged` flag enables nested sandboxes and grants broad host privileges. For remote access, restrict client addresses, enable `-auth-token` and use an encrypted connection.

Or build your own image like this

```Dockerfile
FROM criyle/go-judge:latest AS go-judge 
FROM debian:latest
# install compilers
RUN apt ...
WORKDIR /opt
COPY --from=go-judge /opt/go-judge /opt/mount.yaml /opt/
EXPOSE 5050/tcp 5051/tcp 5052/tcp
ENTRYPOINT ["./go-judge"]
```

## Nix

If you have nix installed, you can install `go-judge` from [nixpkgs](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=go-judge)

```sh
nix-env -iA nixpkgs.go-judge
```
