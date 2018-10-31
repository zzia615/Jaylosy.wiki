### 1.配置IP地址
cd /etc/sysconfig/network-scripts
查找ifcfg-ens文件，然后修改文件内容  
`BOOTPROTO="static"   #静态获取IP`  
`IPADDR=180.16.88.125 #ip地址`  
`GATEWAY=180.16.88.1  #网关`  
`NETMASK=255.255.0.0  #子网掩码`  
`DNS=180.16.88.1      #DNS`  

### 2.添加用户
adduser 用户名  
password 用户名  

### 3.路由转发
`echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf #开启转发`  
`sysctl -p #生效`  
`iptables -t nat -A PREROUTING  -p tcp --dport 80 -j DNAT --to 180.16.88.109:80 #源转发内网`  
`iptables -t nat -A POSTROUTING  -p tcp --dport 80 -j SNAT --to-source 180.16.88.125:80 #内网转发到源`  
`iptables -A INPUT --dport=80 -j ACCEPT -p TCP #开启端口`  
