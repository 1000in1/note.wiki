Selenium
----
* [官网doc](https://www.selenium.dev/documentation/)
* [更多产考](https://selenium-python.readthedocs.io/)

安装 selenium
```shell
pip3 install selenium
```

安装webdriver
```shell
各大浏览器webdriver地址可参见：https://docs.seleniumhq.org/download/
Firefox：https://github.com/mozilla/geckodriver/releases/
Chrome：https://sites.google.com/a/chromium.org/chromedriver/ 或者
http://chromedriver.storage.googleapis.com/index.html
IE：http://selenium-release.storage.googleapis.com/index.html
注：webdriver需要和对应的浏览器版本以及selenium版本对应

```
简单例子
---
```python
# -*- coding: utf-8 -*-
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.action_chains import ActionChains
from selenium.webdriver.common.keys import Keys

import time

chrome_options = webdriver.ChromeOptions()
# 使用headless无界面浏览器模式
#chrome_options.add_argument('--headless') #增加无界面选项
#chrome_options.add_argument('--disable-gpu') #如果不加这个选项，有时定位会出现问题
driverPath='./driver/chromedriver' 
brower = webdriver.Chrome(executable_path=driverPath,chrome_options=chrome_options)
brower.get('https://www.baidu.com')
input_txt = brower.find_element_by_id('kw')
input_txt.send_keys("test")
input_txt.send_keys(Keys.ENTER)
print(input_txt)
#brower.execute_script('alert("To Bottom")')
time.sleep(10)
brower.close()
```

webdriver 提供了一系列的对象定位方法
---
```python
常用的有以下几种：
id定位：find_element_by_id()
name定位：find_element_by_name()
class定位：find_element_by_class_name()
link定位：find_element_by_link_text()
partial link定位：find_element_by_partial_link_text()
tag定位：find_element_by_tag_name()
xpath定位：find_element_by_xpath()
css定位：find_element_by_css_selector()

```
