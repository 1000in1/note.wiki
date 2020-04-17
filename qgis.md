XYZ Tiles
---
02

http://www.google.cn/maps/vt?lyrs=s@820&gl=cn&x={x}&y={y}&z={z}

http://mt2.google.cn/vt/lyrs=m&scale=2&hl=zh-CN&gl=cn&x={x}&y={y}&z={z}

https://webst01.is.autonavi.com/appmaptile?style=6&x={x}&y={y}&z={z}

84

https://tile.openstreetmap.org/{z}/{x}/{y}.png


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


