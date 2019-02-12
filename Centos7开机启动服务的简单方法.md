在`/etc/rc.local`的`exit 0`之前加入一句：

#### 单用户版本：
```
/usr/bin/python /usr/local/ssr/shadowsocks/server.py -c /etc/ssr.json -d start
```

#### 多用户版本：
```
/bin/bash /usr/local/ssr/logrun.sh
```
