```python
# -*- coding: utf-8 -*-
import math
import os 
import numpy
import cv2
import pymysql
import shapefile
 
# 打开数据库连接
db = pymysql.connect(
        host='127.0.0.1',
        port=33060,
        user='root',
        password='123456',
        db='mapdata',
        )
 
# 使用 cursor() 方法创建一个游标对象 cursor
cursor = db.cursor()
 
# 使用 execute()  方法执行 SQL 查询 
count = cursor.execute("SELECT * FROM LANES")
#print("count",count)

B = shapefile.Writer('./boxs')
B.autoBalance = 1
B.field('ID','C','40') 

L = shapefile.Writer('./lines')
L.autoBalance = 1

L.field('ID','C','40') 
L.field('length','C','40')

P = shapefile.Writer('./point')
P.autoBalance = 1

P.field('ID','C','40') 


for i in range(0,count,1): 
        # 使用 fetchone() 方法获取单条数据.
        data = cursor.fetchone()
        ddd = data[5]
        d = ddd.split(',')

        line=[]
        line2=[]
        
        for l in range(0,len(d),3):
                
                print(d[l+0],d[l+1],d[l+2],sep=',',end='\n')
                P.point(float(d[l+0]),float(d[l+1]))
                P.record(data[1])
                
                line.append([float(d[l+0]),float(d[l+1])])
                line2.append([numpy.float32(float(d[l+0])),numpy.float32(float(d[l+1]))])
                #numpy.float32(x)
                
        
        L.line([line])
        L.record(data[1],0)
        cnt = numpy.array(line2) # 必须是array数组的形式
        rect = cv2.minAreaRect(cnt) # 得到最小外接矩形的（中心(x,y), (宽,高), 旋转角度）
        box = cv2.boxPoints(rect) # cv2.boxPoints(rect) for OpenCV 3.x 获取最小外接矩形的4个顶点坐标
        #box = numpy.int0(box)
        print(box)
        bb = box.tolist()
        bb.append(bb[0])
        
        print(bb)

        B.line([bb])
        B.record(data[1])

P.close()

L.close()
# 关闭数据库连接
db.close()

```