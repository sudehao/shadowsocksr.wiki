CentOS7的服务`systemctl`脚本存放在：`/usr/lib/systemd/`，有系统（system）和用户（user）之分，像需要开机不登陆就能运行的程序，存在系统服务里，即：`/usr/lib/systemd/system`目录下

每一个服务以`.service`结尾，一般会分为3部分：[Unit]、[Service]、[Install]

### 首先

在`/usr/lib/systemd/system`下，新建并编辑`ssr.service`：
```
vim /lib/systemd/system/ssr.service
```

#### 单用户版本：
```
[Unit]
Description=Start or stop the ShadowsocksR server
After=network.target
Wants=network.target
 
[Service]
Type=forking
PIDFile=/var/run/shadowsocks.pid
ExecStart=/usr/bin/python /usr/local/ssr/shadowsocks/server.py --pid-file /var/run/shadowsocks.pid -c /etc/ssr.json -d start
ExecStop=/usr/bin/python /usr/local/ssr/shadowsocks/server.py --pid-file /var/run/shadowsocks.pid -c /etc/ssr.json -d stop
 
[Install]
WantedBy=multi-user.target
```
根据自己的路径修改相应的地方
#### 多用户版（mudbjson）：
```
[Unit]
Description=ShadowsocksR server
After=syslog.target
After=network.target
 
[Service]
LimitCORE=infinity
LimitNOFILE=512000
LimitNPROC=512000
Type=simple
WorkingDirectory=/usr/local/ssr
ExecStart=/usr/bin/python /usr/local/ssr/server.py m
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s TERM $MAINPID
Restart=always
 
[Install]
WantedBy=multi-user.target
```
根据自己的路径修改相应的地方[修改]：

WorkingDirectory=[]

ExecStart=/usr/bin/python []/server.py m

#### 保存文件并刷新守护进程：
```
systemctl daemon-reload
```

### 使用命令如下：
启动服务：`systemctl start ssr`

停止服务：`systemctl stop ssr`

重启服务：`systemctl restart ssr`

设置自启：`systemctl enable ssr`

取消自启：`systemctl disable ssr`