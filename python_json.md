```python
# -*- coding: utf-8 -*- 
import json

class ConfigHelper:

    def __init__(self):
        self.info={}

    def open(self,configFile):
        file = open(configFile,'r')
        self.info = json.load(file,encoding='UTF-8')
        file.close()
        print self.info

    def hasKey(self,key):
        return self.info.has_key(key.decode('UTF-8'))

    def getValueByKey(self,key):
        return self.info.get(key.decode('UTF-8'))
    
    def writeToFile(self,dic,fileName):
        print '没有实现啊'

if __name__ == '__main__':
    config = ConfigHelper()
    config.open('1.json')
    print config.getValueByKey('时间')
```