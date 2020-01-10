## Server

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
