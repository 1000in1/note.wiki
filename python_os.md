系统调用
---

```python
# -*- coding: utf-8 -*-
import os
import time

while True:
	r = os.system('ping www.baidu.com -c 1 -w 1')
	if r!=0:
		os.system('paplay 1.wav')
	time.sleep(1)
```

文件
---
```python
# -*- coding: utf-8 -*-
import math
import os 

def loadlane(filename):
        file = open(filename)
        lines = file.readlines()
        count = len(lines)
        #print(count)
        x=[]
        y=[]
        for line in lines:
                d = line.split(',')
                if len(d)>=3:
                        #print(d)
                        x.append(float(d[0]))
                        y.append(float(d[1]))        
        return [x,y]


file_dir = './bin/lane/'
files = os.listdir(file_dir)
files.sort()

for file in files:

    if file.endswith('.mif'):
        
        filename = file[0:-4]
        print(filename)

headstring = '<?xml version="1.0" encoding="utf-8"?>\n\
<kml xmlns="http://earth.google.com/kml/2.1">\n\
<Document>\n\n'

endstring = '\n</Document>\n\
</kml>'

print(headstring)


for file in files:
        #print(file_dir+file)
        ret = loadlane(file_dir+file)
        print('<Placemark>')
        print('<name>%s</name>'%file)
        print('<description>%s</description><geomColor>ff640000</geomColor>'%(file_dir+file))
        print('<LineString>')
        print('<coordinates>')
        l = len(ret[0])
        for i in range(0,l):
                print(ret[0][i],ret[1][i],'100',sep=',', end='\n')
        print('</coordinates>')    
        print('</LineString>')  
        print('</Placemark>\n')      

print(endstring)
```