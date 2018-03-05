如果在安装完mysql之后，用所给的临时密码无法登陆的情况下，可以用如下的命令修改root用户的密码。

先开一个终端运行如下命令：

mysqld_safe --skip-grant-tables&

在另一个终端运行如下命令

mysql -u root mysql

mysql> UPDATE user SET authentication_string=PASSWORD("new password") WHERE user='root';

mysql> FLUSH PRIVILEGES;

