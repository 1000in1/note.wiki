EPSG 4326


XYZ Tiles
---
02

http://www.google.cn/maps/vt?lyrs=s@820&gl=cn&x={x}&y={y}&z={z}

http://mt2.google.cn/vt/lyrs=m&scale=2&hl=zh-CN&gl=cn&x={x}&y={y}&z={z}

https://webst01.is.autonavi.com/appmaptile?style=6&x={x}&y={y}&z={z}

84

http://www.google.cn/maps/vt?lyrs=s@820&x={x}&y={y}&z={z}
`1
https://tile.openstreetmap.org/{z}/{x}/{y}.png


高德卫星：

https://webst01.is.autonavi.com/appmaptile?style=6&x={x}&y={y}&z={z}

http://webst04.is.autonavi.com/appmaptile?style=6&x=843&y=388&z=10

高德路网：

https://wprd01.is.autonavi.com/appmaptile?x={x}&y={y}&z={z}&lang=zh_cn&size=1&scl=2&style=8&ltype=11

http://webrd02.is.autonavi.com/appmaptile?lang=zh_cn&size=1&scale=1&style=8&x=105&y=48&z=7

谷歌路网：

http://mt2.google.cn/vt/lyrs=m&hl=zh-CN&gl=cn&x={x}&y={y}&z={z}

谷歌卫星：

http://mt2.google.cn/vt/lyrs=s&hl=zh-CN&gl=cn&x={X}&y={y}&z={z}

谷歌地形：

http://mt0.google.cn/vt/lyrs=t&hl=zh-CN&gl=cn&x={x}&y={y}&z={z}

OpenStreetMap路网：

https://tile.openstreetmap.org/{z}/{x}/{y}.png

腾讯路网(有问题)：

http://rt1.map.gtimg.com/realtimerender?z={z}&x={x}&y={y}&type=vector&style=0

bing路网(有问题)：

http://r1.tiles.ditu.live.com/tiles/r1321001.png?g=100&mkt=zh-cn

百度路网(有问题)：

http://online4.map.bdimg.com/tile/?qt=tile&x=98&y=36&z=9&;styles=pl&scaler=1&udt=20170406

百度交通(有问题)：

http://its.map.baidu.com:8002/traffic/TrafficTileService?level=19&x=99052&y=20189&time=1373790856265&label=web2D&;v=017








测试代码
---
```python

layer = iface.activeLayer()
selection = layer.selectedFeatures()
print(len(selection))
for feature in selection:
    print("Feature ID: ", feature.id())
    geom = feature.geometry()
    lines = geom.asMultiPolyline()
    #print(line)
    for line in lines:
        for point in line:
            print(point.x(),point.y())
    #layer.dataProvider().deleteFeatures([142])
```


测试代码2
---
```python
layer = iface.activeLayer()
features = layer.getFeatures()

for feature in features:
    # retrieve every feature with its geometry and attributes
    print("Feature ID: ", feature.id())
    # fetch geometry
    # show some information about the feature geometry
    geom = feature.geometry()
    geomSingleType = QgsWkbTypes.isSingleType(geom.wkbType())
    if geom.type() == QgsWkbTypes.PointGeometry:
        # the geometry type can be of single or multi type
        if geomSingleType:
            x = geom.asPoint()
            print("Point: ", x)
        else:
            x = geom.asMultiPoint()
            print("MultiPoint: ", x)
    elif geom.type() == QgsWkbTypes.LineGeometry:
        if geomSingleType:
            x = geom.asPolyline()
            print("Line: ", x, "length: ", geom.length())
        else:
            x = geom.asMultiPolyline()
            print("MultiLine: ", len(x), "length: ", geom.length())
    elif geom.type() == QgsWkbTypes.PolygonGeometry:
        if geomSingleType:
            x = geom.asPolygon()
            print("Polygon: ", x, "Area: ", geom.area())
        else:
            x = geom.asMultiPolygon()
            print("MultiPolygon: ", x, "Area: ", geom.area())
    else:
        print("Unknown or invalid geometry")
    # fetch attributes
    attrs = feature.attributes()
    # attrs is a list. It contains all the attribute values of this feature
    print(attrs)
```


