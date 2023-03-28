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

---

上面的代码不能工作

udpSend.py

```python

from socket import *
import struct

HOST = '239.255.76.67'
PORT = 7667
BUFSIZE = 1024

ADDR = (HOST, PORT)

udpCliSock = socket(AF_INET, SOCK_DGRAM)

udpCliSock.setsockopt(IPPROTO_IP, IP_MULTICAST_TTL, 2)
udpCliSock.setsockopt(IPPROTO_IP, IP_MULTICAST_LOOP, 1)


# 设置多播组地址和端口
multicast_group = HOST
server_address = ('', PORT)

# 将 Socket 加入多播组
group = inet_aton(multicast_group)
mreq = struct.pack('4sL', group, INADDR_ANY)

udpCliSock.setsockopt(IPPROTO_IP, IP_ADD_MEMBERSHIP, mreq)
#udpCliSock.setsockopt(SOL_SOCKET, SO_BINDTODEVICE, b'wlp2s0')

data = 'wahaha\r\nwahaha\r\nwahaha\r\nwahaha\r\n'
d = bytes(data, encoding='utf-8')
print(d)
udpCliSock.sendto(d, ADDR)
udpCliSock.close()
```

---
udpRecv.py

```python
#!/usr/bin/env python
# -*- coding:utf-8 -*-
import struct
from socket import *

HOST = '0.0.0.0'
MCAST_ADDR = '239.255.76.67'
PORT = 1060  # 7667
BUFSIZE = 1024
ADDR = (HOST, PORT)

udpSerSock = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)

# 设置多播组地址和端口
multicast_group = MCAST_ADDR
server_address = ('', PORT)

# 将 Socket 加入多播组
group = inet_aton(multicast_group)
mreq = struct.pack('4sL', group, INADDR_ANY)

udpSerSock.setsockopt(IPPROTO_IP, IP_ADD_MEMBERSHIP, mreq)
udpSerSock.setsockopt(IPPROTO_IP, IP_MULTICAST_TTL, 255)


udpSerSock.bind(ADDR)

while True:
    data, ADDR = udpSerSock.recvfrom(1024*1024*4)
    if not data:
        break
    print(len(data), type(data))

udpSerSock.close()

```

