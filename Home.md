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

### Client

```shell
> websocks client --help

Usage: websocks client [OPTIONS] [ADDRESS]...

  run a http server as websocks client

Options:
  -P, --proxy-policy [AUTO|PROXY|DIRECT|GFW]
                                  AUTO: auto judge; PROXY: always proxy;
                                  DIRECT: always direct; GFW: use rule list

  -S, --server-url TEXT           websocket url with username and password
  -R, --rulefile FILE             rule file absolute path
  -c, --configuration TEXT
  --help                          Show this message and exit.
```

* `-P`: 决定 websocks client 的代理策略，默认为 AUTO。PROXY 模式为全部代理，此情况下任何经过 websocks client 的网络流量都会通过远程服务器转发。AUTO 模式则更适合普通上网需求，请参考[代理策略](https://github.com/abersheeran/websocks/wiki/%E4%BB%A3%E7%90%86%E8%A7%84%E5%88%99)。

* `-R` 除 websocks 默认的黑白名单文件外，还可以指定自己的代理规则文件以适应不同网络环境。一般来说，不需要使用此选项。

* `-S` 指定远程服务器，格式为 `[ws|wss]://USERNAME:PASSWORD@HOST:PORT(/PATH)`，一般来说 `/PATH` 参数可忽略，但若把 websocks 服务端部署在指定的 URL 下，则可使用此参数。

* `-C` 可以指定配置文件路径，默认的配置文件路径在 `~/.websocks/config.yml` 中。配置文件主要用于固定启动参数，避免每次启动客户端都需要输入大串的命令，**这是一个可选项而不是必须项**。
  - `host` 决定监听的 host，默认 `127.0.0.1`。
  - `port` 决定监听的端口，默认 `3128`。
  - `proxy_policy` 参数决定代理策略，默认 `AUTO`。
  - `rulefiles` 参数需要一个列表，用于自定义名单。
  - `servers` 参数需要一个列表，用于定义多个服务器链接。
  - `server_index` 需要一个自然数，用于指定客户端启动时使用 `servers` 中第几个链接(从 0 开始数起)，默认 `0`。

除上述选项外，还有命令行参数 `ADDRESS`，由于 `websocks client` 默认监听 `127.0.0.1:3128`，在某些情况下可能不适用，可以使用此参数更改监听的地址。例如 `websocks client -S USERNAME:PASSWORD@HOST:PORT 0.0.0.0 9999`

### Server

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

应使用 nginx、caddy 等反向代理服务器进行反向代理(使用 WebSocket 的反向代理配置即可)，并**配置 TSL 证书**。

## TODO

客户端：

- [ ] 支持流量、网速、延迟等统计数据

- [ ] web 端界面用于管理客户端与服务器

服务端：

- [ ] 支持流量统计.

- [ ] 提供 websocket 接口用于管理
