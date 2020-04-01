```python
#!/usr/bin/python
# -*- coding:utf-8 -*-

import datetime
starttime = datetime.datetime.now()
lasttime = starttime
starttimeFlag = 0
def elapsedTime():
	global lasttime
	c = datetime.datetime.now()
	t = (c-starttime).microseconds/1000.0
	t2 = (c - lasttime).microseconds/1000.0
	lasttime = c
	return [t2,t]
def showElapsedTime(str):
	t = elapsedTime()
	print (str,t)
def showHex3(lable,buf,length):
    i=0
    c=' '
    count = int(length/16)
    last = length%16

    print (lable,count,last)

    if type(buf) is bytes:
        for i in range(0,count,1):
            print ('%08x'%(i*16), end='\t')
            for j in range(0,16,1):
                    print ('%02X' % buf[i*16+j], end=' ')
            print ('\t', end='')
            for j in range(0,16,1):
                c = chr(buf[i*16+j])
                if c<' ' or c>'~':
                    c='.'
                print (c, end='')

            print ('')

        if last>0:
            print ('%08x'%((i+1)*16), end='\t')
            for i in range(16*count,length,1):
                print ('%02X' % buf[i], end=' ')

            for i in range(0,16-last,1):
                print ('  ', end='')
            print ('\t', end='\t')

            for i in range(16*count,length,1):
                c = chr(buf[i])
                if c < ' ' or c>'~':
                    c = '.'
                print (c, end='')
        print ('')

    if type(buf) is str:

        for i in range(0,count,1):
            print ('%08x'%(i*16), end='\t')
            for j in range(0,16,1):
                    print ('%02X' % ord(buf[i*16+j]), end=' ')
            print ('\t', end='')
            for j in range(0,16,1):
                c = buf[i*16+j]
                if c<' ':
                    c='.'
                print (c, end='')

            print ('')

        if last>0:
            print ('%08x'%((i+1)*16), end='\t')
            for i in range(16*count,length,1):
                print ('%02X' % ord(buf[i]), end=' ')

            for i in range(0,16-last,1):
                print ('  ', end='')
            print ('\t', end='\t')

            for i in range(16*count,length,1):
                c = buf[i]
                if c < ' ':
                    c = '.'
                print (c, end='')
        print ('')

def showHex311(lable,buf,length):
    i=0
    c=' '
    print(type(buf)) 
    count = int(length/16)
    last = length%16

    print (lable,count,last)

    for i in range(0,count,1):
        print ('%08x'%(i*16), end='\t')
        for j in range(0,16,1):
            print ('%02X' % ord(buf[i*16+j]), end=' ')
        print ('\t', end='')
        for j in range(0,16,1):
            c = buf[i*16+j]
            if c<' ':
                c='.'
            print (c, end='')

        print ('')

    if last>0:
        print ('%08x'%((i+1)*16), end='\t')
        for i in range(16*count,length,1):
            print ('%02X' % ord(buf[i]), end=' ')

        for i in range(0,16-last,1):
            print ('  ', end='')
        print ('\t', end='\t')

        for i in range(16*count,length,1):
            c = buf[i]
            if c < ' ':
                c = '.'
            print (c, end='')
    print ('')

if __name__ == '__main__':
    s = 'dajiahaoa\bdsasdasd\nasdasdasdd\0ajiah\aaoadsasdasda\rsdasdasddajia\thaoadsasdasdasdasdasddajiahaoadsasdasdasdasdasd'
    elapsedTime()
    showHex3('s:',s,len(s))
    showElapsedTime('showHex')

```