---
```bash
python3 -m http.server 8000
```

```python

import http.server
import socketserver
import socket
class HTTPServerV6(http.server.HTTPServer):
  address_family = socket.AF_INET6

Handler = http.server.SimpleHTTPRequestHandler
server = HTTPServerV6(('::', 8081), Handler)
server.serve_forever()
```

* [mysql](https://github.com/1000in1/note/wiki/python_mysql)
* [opencv](https://github.com/1000in1/note/wiki/python_opencv)
* [json](https://github.com/1000in1/note/wiki/python_json)
* [udp sample:server client](https://github.com/1000in1/note/wiki/python_udp)
* [matplotlib](https://github.com/1000in1/note/wiki/python_matplotlib)
* [pygame](https://github.com/1000in1/note/wiki/python_pygame)
* [OS](https://github.com/1000in1/note/wiki/python_os)
* [pyproj](https://github.com/1000in1/note/wiki/python_pyproj)
* [QT](https://github.com/1000in1/note/wiki/python_qt)

* [showHEX](https://github.com/1000in1/note/wiki/python_showhex)

* [map](https://github.com/1000in1/note/wiki/python_map)


