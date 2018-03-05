phpize
./configure --with-php-config=/usr/local/php-5.6.16/bin/php-config --with-mysql=/usr/local/mysql --with-zlib-dir=/usr/local/lib/
make
make install

编辑php.ini将编译好的扩展添加到php.ini里。