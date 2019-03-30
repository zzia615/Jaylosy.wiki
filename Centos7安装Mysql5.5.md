安装依赖包

`yum install -y perl-Module-Install.noarch`

安装下载工具

`yum install -y wget`

下载服务端rpm

`wget https://dev.mysql.com/get/Downloads/MySQL-5.5/MySQL-server-5.5.62-1.el7.x86_64.rpm`

下载客户端rpm

`wget https://dev.mysql.com/get/Downloads/MySQL-5.5/MySQL-client-5.5.62-1.el7.x86_64.rpm`

安装rpm

`rpm -ivh MySQL-server-5.5.62-1.el7.x86_64.rpm`

`rpm -ivh MySQL-client-5.5.62-1.el7.x86_64.rpm`

查看安装结果

`rpm -qa|grep -i mysql`