首先从freetype官网下载最新的安装包。

然后在本地解压并使用如下命令进行编译安装：

./configure --prefix=/usr/local/freetype

make

make install


编译安装libpng

cd /Users/username/Downloads/libpng-1.6.24/

./configure --prefix=/usr/local/libpng

make

make install


编译安装jpeg

cd jpeg-9b/


/configure --prefix=/usr/local/jpeg --enable-shared --enable-static

make

make install


安装zlib

cd /Users/david/Downloads/zlib-1.2.8

./configure --prefix=/usr/local/zlib

make

make install



安装pkg-config

cd pkg-config-0.29.1

./configure --prefix=/usr/local/pkg-config --with-internal-glib

make

make install




下载一个新的gd源代码文件进行编译安装：



下载一个与系统自带版本一样的php，然后cd到这个新下载的目录的ext/gd目录下