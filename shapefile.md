```python

from mydb import DBHelper
import shapefile
import json

db = DBHelper.DBHelper()

def test():

    
    L = shapefile.Writer('./lines')
    L.autoBalance = 1
    L.field('ID','C','40') 
    L.field('length','C','40')

    prefix = 'HAD_20170920_'
    cur = db.conn.cursor()
    cur.execute('SELECT LaneID,data FROM auto.HAD_20170920_ROAD_LANE_GEO;')
    ds = cur.fetchall()
    for d in ds:
        jsonstr = d[1].replace('\'','\"')
        #print(jsonstr)
        data2 = json.loads(jsonstr)
        #print(d[0],data2)
        lines = []
        if data2['t']=='Pline':
            for p in data2['d']:
                #print(p)
                lines.append([float(p[0]),float(p[1])])

            L.line([lines])
            #L.lineZ([lines])#[x,y,z,m]
            L.record(d[0],0)

        if data2['t']=='Line':
            p = data2['d']
            #print(p)
            lines.append([float(p[0]),float(p[1])])
            lines.append([float(p[2]),float(p[3])])

            L.line([lines])
            L.record(d[0],0)

    cur.close()
    db.conn.commit()

    L.close()


def test2():

    
    L = shapefile.Writer('./points')
    L.autoBalance = 1
    L.field('ID','C','40') 
    L.field('length','C','40')
    L.field('type','C','40')

    prefix = 'HAD_20170920_'
    cur = db.conn.cursor()
    cur.execute('SELECT a.ObjectID,a.Obj_Type,b.ObjectID,b.X,b.Y,b.Z FROM auto.HAD_20170920_HAD_OBJECT a,auto.HAD_20170920_OBJECT_GEO_POINT b where a.Obj_Type=18 and a.ObjectID=b.ObjectID;')
    ds = cur.fetchall()
    for d in ds:
        print(d)
        x = float(d[3])
        y = float(d[4])
        z = float(d[5])

        L.point(x,y)
        L.record(d[0],z,d[1])

    cur.close()
    db.conn.commit()
    L.close()


test2()

```