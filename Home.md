## Install

需在版本大于 3.6 的 Python 上安装。Windows/MacOS/Linux 均可。

```shell
pip install -U websocks --user
```

或者直接从 Github 上安装最新版本（不稳定）

```
pip install -U git+https://github.com/abersheeran/websocks --user
```

## Command

websocks 下有两个子命令——`client`、`server`

```shell
> websocks client --help

Usage: websocks client [OPTIONS] [ADDRESS]...

Options:
  -P, --policy [AUTO|PROXY]
  -S, --server TEXT          USERNAME:PASSWORD@HOST:PORT  [required]
  -R, --rulefile TEXT        rule file absolute path
  --help                     Show this message and exit.
```

* `-P`: 决定 websocks client 的代理策略，默认为 AUTO。PROXY 模式为全部代理，此情况下任何经过 websocks client 的网络流量都会通过远程服务器转发。AUTO 模式则更适合普通上网需求，请参考[代理策略](https://github.com/abersheeran/websocks/wiki/%E4%BB%A3%E7%90%86%E8%A7%84%E5%88%99)。

* `-R` 除 websocks 默认的黑白名单文件外，还可以指定自己的代理规则文件以适应不同网络环境。一般来说，不需要使用此选项。

* `-S` 指定远程服务器，格式为 `USERNAME:PASSWORD@HOST:PORT`

除上述选项外，还有命令行参数 `ADDRESS`，由于 `websocks client` 默认监听 `127.0.0.1:3128`，在某些情况下可能不适用，可以使用此参数更改监听的地址。例如 `websocks client -S USERNAME:PASSWORD@HOST:PORT 0.0.0.0 9999`

```shell
> websocks server --help
Usage: websocks server [OPTIONS] [ADDRESS]...

Options:
  -U, --userpass TEXT  USERNAME:PASSWORD  [required]
  --help               Show this message and exit.
```

* `-U` 指定服务器允许的用户名密码。允许多次使用以启用多个用户：`websocks server -U USERNAME:PASSWORD -U OTHERUSER:PASSWORD`。

与 `websocks client` 相同，`websocks server` 也允许使用 `ADDRESS` 参数更改默认的监听地址 `0.0.0.0 8765`。

## Security

在启动服务端后，应使用 nginx、caddy 等反向代理服务器进行反向代理，并**配置 TSL 证书**。

如果能够配置 CDN 代理 websocket 连接，那是最好的。

## TODO

- [ ] 实现 UDP 支持。

客户端：

- [ ] 支持流量、网速、延迟等统计数据

- [ ] web 端界面用于管理客户端与服务器

服务端：

- [ ] 支持流量统计.

- [ ] 提供 websocket 接口用于管理
