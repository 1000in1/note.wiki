python

udp server
---
```python
#!/usr/bin/env python
# -*- coding:utf-8 -*-

from socket import *
import sys
sys.path.append('../') # 添加自己指定的搜索路径
import common.hexShow as hewShow


HOST = '239.255.76.67'
PORT = 7667
BUFSIZE = 1024
hewShow.showHex3('recv',HOST,len(HOST))
ADDR = (HOST, PORT)

udpSerSock = socket(AF_INET, SOCK_DGRAM)
udpSerSock.bind(ADDR)

while True:
    data, ADDR = udpSerSock.recvfrom(1024*1024*4)
    if not data:
        break
    #print (len(data),type(data))
    hewShow.showHex3('recv1',data,len(data))

udpSerSock.close()

```

udp client
---
```python
from socket import *

HOST = '239.255.76.67'
PORT = 7667
BUFSIZE = 1024

ADDR = (HOST, PORT)

udpCliSock = socket(AF_INET, SOCK_DGRAM)

data = 'wahaha\r\nwahaha\r\nwahaha\r\nwahaha\r\n'

udpCliSock.sendto(data,ADDR)
udpCliSock.close()
```
