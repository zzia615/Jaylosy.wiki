### 1.配置IP地址
cd /etc/sysconfig/network-scripts
查找ifcfg-ens文件，然后修改文件内容  
`BOOTPROTO="static"   #静态获取IP`  
`IPADDR=180.16.88.125 #ip地址`  
`GATEWAY=180.16.88.1  #网关`  
`NETMASK=255.255.0.0  #子网掩码`  
`DNS=180.16.88.1      #DNS`  

### 2.添加用户
`adduser ftpuser  #添加用户ftpuser`  
`passwd ftpuser  #设置用户ftpuser的密码`  

### 3.路由转发
`echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf #开启转发`  
`sysctl -p #生效`  
`iptables -t nat -A PREROUTING  -p tcp --dport 80 -j DNAT --to 180.16.88.109:80 #源转发内网`  
`iptables -t nat -A POSTROUTING  -p tcp --dport 80 -j SNAT --to-source 180.16.88.125:80 #内网转发到源`  
`iptables -A INPUT --dport=80 -j ACCEPT -p TCP #开启端口`  

### 4.yum命令
`yum -y install git #跳过确认安装git`  
`yum install git #不跳过确认安装git`  
`yum -y remove git #跳过确认卸载git`  
`yum remove git #不跳过确认卸载git`  
`yum search git #搜索可用包`  
`yum update #更新Centos`  

### 5.systemctl命令
`systemctl start iptables #启动iptables规则`  
`systemctl stop iptables #停止iptables规则`  
`systemctl restart iptables #重启iptables规则`  
`systemctl enable iptables #开机自动启动iptables规则`  
`systemctl disable iptables #开机禁止启动iptables规则`  

### 6.netstat命令
`netstat -lnp #查看所有端口占用情况`  
`netstat -lnp|grep 88 #查看88端口占用情况`  

### 7.ps命令
`ps 1777 #查看pid=1777的进程`  

### 8.kill命令
`kill -9 1777 #终止进程1777`  

### 9.top命令
`top #查看实时进程信息包括内存占用等`   

### 10.chmod命令
> 语法为：chmod abc file   
>其中a,b,c各为一个数字，分别表示User、Group、及Other的权限。   
>r=4，w=2，x=1   
>若要rwx属性则4+2+1=7；   
>若要rw-属性则4+2=6；   
>若要r-x属性则4+1=5。   

`chmod 700 /home/test #赋予用户读写执行的权限`  

### 11.修改默认mirror
`mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup #备份`  
`wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo #下载阿里云配置`  
`yum makecache #生成缓存`  