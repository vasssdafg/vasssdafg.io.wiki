0.环境

系统环境: centos 6.8
nginx版本: 1.11.3
1.下载指南

使用以下命令可以下载nginx1.11.3
# wget https://nginx.org/download/nginx-1.11.3.tar.gz
2.必要软件安装指南

安装pcre
#  yum -y install pcre*
安装 openssl
#  yum -y install openssl*
安装 gzip 类库
#  yum -y install zlib zlib-devel
3.nginx安装指南

解压刚下载的nginx包
#  tar -zxvf  nginx-1.11.3.tar.gz
进入解压出来的文件夹中
#  cd nginx-1.11.3
使用 configure 进行配置，这里配置的都是几个常用的模块
#  ./configure --prefix=/usr/local/nginx --with-http_ssl_module --with-http_stub_status_module --with-pcre
配置完成后，使用 make & make install 两个命令来进行编译与安装
#  make
#  make install
至此 nginx的安装已经完成,可以使用以下命令来使用nginx
#  /usr/local/nginx/sbin/nginx                    ##启动nginx
#  /usr/local/nginx/sbin/nginx -s quit            ##停止nginx
#  /usr/local/nginx/sbin/nginx -s reload          ##重新加载配置文件
#  /usr/local/nginx/sbin/nginx -t                ##测试你的配置文件是否有误
启动好了nginx ,你现在可以打开你的浏览器并输入以下地址 http://localhost 看是否进入了你的nginx页面