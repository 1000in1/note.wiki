python

udp server
---
```python
# encoding: utf-8
from socket import *
import os,struct

HOST='127.0.0.1'
PORT=12345
BUFSIZ=1024
ADDR=(HOST, PORT)
sock=socket(AF_INET, SOCK_STREAM)
sock.bind(ADDR)
sock.listen(5)
while(True):
    tcpClientSock, addr=sock.accept()
    data=tcpClientSock.recv(4)
    l, = struct.unpack("<i4", data)
    print "%d"%l
    data = tcpClientSock.recv(l)
    print data

tcpClientSock.close()


sock.close()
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
