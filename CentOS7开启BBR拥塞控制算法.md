## 升级内核

开启BBR拥塞控制算法的要求是Linux内核4.9以上版本，现在主流的Linux发行版内核还停留在2.x，我们需要先升级Linux内核版本。

首先查看你的Linux内核版本。
```
[root@centos-512mb-sfo2-01 ~]# uname -a
Linux centos-512mb-sfo2-01 4.12.1-1.el7.elrepo.x86_64 #1 SMP Thu Jul 13 07:25:32 EDT 2017 x86_64 x86_64 x86_64 GNU/Linux
```

首先，我们需要增加一个 ELRepo 源。

首先，让我们添加 ELRepo GPG key：
```
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
```

添加源：
```
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm
```

安装 fastestmirror
```
yum install yum-plugin-fastestmirror
```

安装最新Kernel
```
yum --enablerepo=elrepo-kernel install kernel-ml
```

切换到刚刚下载的新内核
```
grub2-set-default 0
```

重启后，通过 uname -a 查看内核是否成功切换到最新的版本，确认后，我们进入下一步开启BBR。

## 开启BBR

在`/etc/sysctl.conf`中加入以下两句：
```
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
```

保存执行
```
sysctl -p
```

检查是否成功设置
```
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.ipv4.tcp_congestion_control
```

分别查看可以用和现在使用的拥塞控制算法
```
[root@centos-512mb-sfo2-01 ~]# sysctl net.ipv4.tcp_available_congestion_control
net.ipv4.tcp_available_congestion_control = bbr cubic reno
[root@centos-512mb-sfo2-01 ~]# sysctl net.ipv4.tcp_congestion_control
net.ipv4.tcp_congestion_control = bbr
```

检查BBR是否正常运行
```
lsmod | grep tcp_bbr
tcp_bbr                16384  21
```

