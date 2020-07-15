

google map 
```python
# 经纬度反算切片行列号 3857坐标系
def deg2num(lat_deg, lon_deg, zoom):
    #http://www.google.cn/maps/vt?lyrs=s@815&gl=cn&x=107&y=49&z=7
    #http://www.google.cn/maps/vt?lyrs=s@820&x=215872&y=99486&z=18
    lat_rad = math.radians(lat_deg)
    n = 2.0 ** zoom
    xtile = int((lon_deg + 180.0) / 360.0 * n)
    ytile = int((1.0 - math.log(math.tan(lat_rad) + (1 / math.cos(lat_rad))) / math.pi) / 2.0 * n)
    return (xtile, ytile)
```