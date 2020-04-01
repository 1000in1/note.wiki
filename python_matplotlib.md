```python
# -*- coding: utf-8 -*-
import math
import matplotlib.pyplot as plt


def inSegment(p,line,line2):
    '''
    检查某交点是否在线段line上（不含line的端点），在求交点时已经确认两条直线不平行
    所以，对于竖直的line，line2不可能竖直，却有可能水平，所以检查p是否在line2上，只能检查x值即p[0]
    '''
    if line[0][0] == line[1][0]:#如果line竖直
        if  p[1] > min(line[0][1],line[1][1]) and p[1] < max(line[0][1],line[1][1]):
            #if p[1] >= min(line2[0][1],line2[1][1]) and p[1] <= max(line2[0][1],line2[1][1]):
            if p[0] >= min(line2[0][0],line2[1][0]) and p[0] <= max(line2[0][0],line2[1][0]):
                return True
    elif line[0][1] == line[1][1]:#如果line水平
        if p[0] > min(line[0][0],line[1][0]) and p[0] < max(line[0][0],line[1][0]):
            #if p[0] >= min(line2[0][0],line2[1][0]) and p[0] <= max(line2[0][0],line2[1][0]):
            if p[1] >= min(line2[0][1],line2[1][1]) and p[1] <= max(line2[0][1],line2[1][1]):
                return True
    else:
        if p[0] > min(line[0][0],line[1][0]) and p[0] < max(line[0][0],line[1][0]):
            #line为斜线时，line2有可能竖直也有可能水平，所以对x和y都需要检查
            if p[1] >= min(line2[0][1],line2[1][1]) and p[1] <= max(line2[0][1],line2[1][1]) and p[0] >= min(line2[0][0],line2[1][0]) and p[0] <= max(line2[0][0],line2[1][0]):
                return True
    return False

def getLinePara(line):
    '''简化交点计算公式'''
    a = line[0][1] - line[1][1]
    b = line[1][0] - line[0][0]
    c = line[0][0] *line[1][1] - line[1][0] * line[0][1]
    return a,b,c
def getLineLength(p1,p2):
    print p1,p2
    dx = p2[0]-p1[0]
    dy = p2[1]-p1[1]
    l = math.sqrt(dx*dx+dy*dy)
    print l
    return l


def getCrossPoint(line1,line2):
    if (line1[0][0]==line2[0][0] and line1[0][1]==line2[0][1]):
        return line1[0]
    if (line1[0][0]==line2[1][0] and line1[0][1]==line2[1][1]):
        return line1[0]
    if (line1[1][0]==line2[0][0] and line1[1][1]==line2[0][1]):
        return line1[1]
    if (line1[1][0]==line2[1][0] and line1[1][1]==line2[1][1]):
        return line1[1]



    '''计算交点坐标，此函数求的是line1中被line2所切割而得到的点，不含端点'''
    a1,b1,c1 = getLinePara(line1)
    a2,b2,c2 = getLinePara(line2)
    d = a1* b2 - a2 * b1
    p = [0,0]
    if d == 0:#d为0即line1和line2平行
        return []
    else:
        p[0] = (b1 * c2 - b2 * c1)*1.0 / d#工作中需要处理有效位数，实际可以去掉round()
        p[1] = (c1 * a2 - c2 * a1)*1.0 / d
    #p = tuple(p)
    
    if inSegment(p,line1,line2): #and getLineLength(p,line1[0]) < 1e-3 and getLineLength(p,line1[1]) < 1e-3:
        #print(p)
        return p
    else:
        return []


if __name__ == '__main__':

    line1=[[0,1],[1,1]]
    line2=[[0,0],[1,1]]
    p = getCrossPoint(line1,line2)

    x=[]
    y=[]
    for i in line1:
        x.append(i[0])
        y.append(i[1])
    plt.plot(x,y,'x-g')

    x=[]
    y=[]
    for i in line2:
        x.append(i[0])
        y.append(i[1])
    plt.plot(x,y,'x-b') 
    if len(p)>=2:
        x=[p[0]]
        y=[p[1]]
        plt.plot(x,y,'*r') 

    plt.axis('equal')
    plt.show()
```