Welcome to the docker wiki!

安装
---
```
sudo apt install docker.io
```

搜索
---
```
docker search node
```

拉取
---
```
sudo docker pull ubuntu
```

查看镜像
---
```
sudo docker images
```

提交镜像
---
```
sudo docker commit -m="up" 9c7564026a76 test
```


运行镜像
---
```
sudo docker run -i -t -p 8000:80 -v /home/xxxx/share:/share test
```

删除镜像
---
```
sudo docker rmi test2
```

查看容器
---
```
sudo docker container list
```


常用工具
---
```
apt-get update
apt install net-tools       # ifconfig 
apt install iputils-ping     # ping

sudo docker run -i -t -p 33060:3306 -v /home/xxxx/share:/share --name mysql -e MYSQL_ROOT_PASSWORD=123456 mysql
```



1.可以启动多个MySQL服务，因为我们启动的是容器，容器可以有多个，只要容器名字映射段端口不一样就可以了，例如：

$ sudo docker run --name dbdb -e MYSQL_ROOT_PASSWORD=123456 -p 6666:3306 -d mysql

2.查看所有容器（启动状态或者关闭状态）

$ sudo docker ps -a

3.启动和关闭容器

启动命令：

$ sudo docker start pwc-mysql   //通过指定容器名字
$ sudo docker start 73f8811f669e  //通过指定容器ID
关闭命令：

$ sudo docker stop pwc-mysql   //通过指定容器名字
$ sudo docker stop 73f8811f669e  //通过指定容器ID


# 查看docker详细信息

docker info

 

# 获取当前节点所有容器

docker ps -a

 

# 管理容器生命周期

docker [start|stop|restart] <containerID|containerName>

 

# 查看容器日志

docker logs <containerID|containerName>

 

# 查看容器详细信息

docker inspect [containerID|imageID]

 

# 进入容器

docker exec -it <containerID|containerName> /bin/sh

 

# 删除容器

docker rm -f <containerID|containerName>

 

# 删除镜像

docker rmi -f <imageID|imageName:tag>

 

# 查看正在运行的容器资源使用情况

docker stats <containerID|containerName>

 

# 显示容器中正在运行的进程

docker top <containerID|containerName>
