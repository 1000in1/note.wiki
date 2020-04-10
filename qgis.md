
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
