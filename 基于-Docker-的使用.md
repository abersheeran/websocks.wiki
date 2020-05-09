本仓库直接连接了 [hub.docker.com](https://hub.docker.com/r/abersheeran/websocks)，故而直接使用 docker-compose 即可启动服务。

docker 镜像的版本号与 GitHub/PyPi 上代码版本号保持一致，不指定版本号则默认使用最新版。如果你不懂网络编程，不推荐使用最新版的代码。

以下为 Server/Client 的使用样例

## Server

```python
version: '3'
services:
  websocks:
    image: abersheeran/websocks
    command: websocks server -U USERNAME:PASSWORD -U OTHERUSER:PASSWORD 0.0.0.0 8765
    ports:
      - "127.0.0.1:8765:8765"
    restart: always
```

## Client

```python
version: '3'
services:
  websocks:
    image: abersheeran/websocks
    command: websocks client -S USERNAME:PASSWORD@HOST:PORT 0.0.0.0 3128
    ports:
      - "127.0.0.1:3128:3128"
    restart: always
```
