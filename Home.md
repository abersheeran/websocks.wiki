## 使用说明

websocks 分两个部分： `client` 与 `server`。

### 第一步

#### 普通启动命令

首先需要使用 `pip install websocks` 安装。

然后可以使用启动命令：

- 启动服务端使用： `websocks server -U USERNAME:PASSWORD -U OTHERUSER:PASSWORD`

- 启动客户端使用： `websocks client -S USERNAME:PASSWORD@HOST:PORT`

#### 通过 docker 启动

如果你的PC/服务器上没有安装 Python3.6+，并且你并不想安装，那么可以使用 docker 去启动 websocks。

以下分别为服务端和客户端的 `docker-compose.yml` 样例。

```python
version: '3.3'
services:
  websocks:
    image: abersheeran/websocks
    command: websocks server -U USERNAME:PASSWORD -U OTHERUSER:PASSWORD
    ports:
      - "127.0.0.1:8765:8765"
    restart: always
```

```python
version: '3.3'
services:
  websocks:
    image: abersheeran/websocks
    command: websocks client -S USERNAME:PASSWORD@HOST:PORT 0.0.0.0 3128
    ports:
      - "3128:3128"
    restart: always
```

如果你不懂 docker，也没关系，你只需要安装好 docker 与 docker-compose。然后在任意路径创建 `docker-compose.yml` 文件，写入如上内容并将一些需要你自己填写的部分替换。最后在同一目录下执行 `docker-compose up -d`，服务将能启动。

需要更新时，使用 `docker-compose pull; docker-compose up -d` 命令即可。

### 第二步

在启动服务端后，应使用 nginx、caddy 等反向代理服务器进行反向代理，并配置 SSL 证书。如果能够配置 CDN 代理 websocket 连接，那是最好的。

在启动客户端后，可使用 [proxifier](https://www.proxifier.com/) 等工具将本地 TCP 走 websocks 在本地建立的 socks5 代理。**websocks 并不会愚蠢的把你所有数据流量都通过远程服务器发送，所以尽可放心。**

## 将要做的

- [ ] 实现 UDP 支持。

客户端：

- [ ] 支持流量、网速、延迟等统计数据

- [ ] web 端界面用于管理客户端与服务器

服务端：

- [ ] 支持流量统计.

- [ ] 提供 websocket 接口用于管理
