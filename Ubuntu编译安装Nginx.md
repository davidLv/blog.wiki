因为Nginx安装时候依赖pcre以及zlib库，所以要先安装pcre和zlib库:

sudo apt-get install libpcre3 libpcre3-dev

sudo apt-get install zlib1g

sudo apt-get install zlib1g.dev



然后用如下命令编译安装

./configure --prefix=/usr/local/nginx

make

make install