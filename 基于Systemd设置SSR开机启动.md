CentOS7的服务`systemctl`脚本存放在：`/usr/lib/systemd/`，有系统（system）和用户（user）之分，像需要开机不登陆就能运行的程序，存在系统服务里，即：`/usr/lib/systemd/system`目录下

每一个服务以`.service`结尾，一般会分为3部分：[Unit]、[Service]、[Install]

首先在`/usr/lib/systemd/system`下，新建并编辑`ssr.service`：
```
vim /lib/systemd/system/ssr.service
```
