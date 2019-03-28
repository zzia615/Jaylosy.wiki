系统采用centos7

1.安装dotnet core运行环境
添加源

`sudo rpm -Uvh https://packages.microsoft.com/config/rhel/7/packages-microsoft-prod.rpm`

安装

`sudo yum update`

`sudo yum install aspnetcore-runtime-2.2`

检查安装

`dotnet -v`

2.安装apache

`sudo yum -y install httpd mod_ssl`

3.配置apache（配置文件位置/etc/httpd/conf.d/）
新增文件 helloworld.conf
配置内容如下

    <VirtualHost *:*>

    RequestHeader set "X-Forwarded-Proto" expr=%{REQUEST_SCHEME}

    </VirtualHost>

    <VirtualHost *:80>

    ProxyPreserveHost On

    ProxyPass / http://127.0.0.1:5000/

    ProxyPassReverse / http://127.0.0.1:5000/

    ServerName www.example.com

    ServerAlias *.example.com

    ErrorLog ${APACHE_LOG_DIR}helloapp-error.log

    CustomLog ${APACHE_LOG_DIR}helloapp-access.log common

    </VirtualHost>
测试配置是否正确

`sudo service httpd configtest`

重新启动apache

`sudo systemctl restart httpd`

`sudo systemctl enable httpd`

4.创建服务文件（位置/etc/systemd/system/helloworld.service）

    [Unit]
    Description=Example .NET Web API App running on CentOS 7

    [Service]
    WorkingDirectory=/var/www/helloapp
    ExecStart=/usr/local/bin/dotnet /var/www/helloapp/helloapp.dll
    Restart=always
    # Restart service after 10 seconds if the dotnet service crashes:
    RestartSec=10
    KillSignal=SIGINT
    SyslogIdentifier=dotnet-example
    User=apache
    Environment=ASPNETCORE_ENVIRONMENT=Production 

    [Install]
    WantedBy=multi-user.target


5.启动服务

`sudo systemctl enable kestrel-helloapp.service`

`sudo systemctl start kestrel-helloapp.service`

`sudo systemctl status kestrel-helloapp.service`
