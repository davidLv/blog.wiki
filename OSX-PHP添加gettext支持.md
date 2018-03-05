phpize
./configure --with-gettext=/usr/local/opt/gettext
make
make install

编辑php.ini添加gettext.so扩展。