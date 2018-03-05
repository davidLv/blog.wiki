用JDBC连接Mysql 5.6的时候，log里面一直有如下的warning, 虽然并不是error，但是log里面在每次连接数据库的时候会一直打印这个warning.

WARN: Establishing SSL connection without server's identity verification is not recommended. According to MySQL 5.5.45+, 5.6.26+ and 5.7.6+ requirements SSL connection must be established by default if explicit option isn't set. For compliance with existing applications not using SSL the verifyServerCertificate property is set to 'false'. You need either to explicitly disable SSL by setting useSSL=false, or set useSSL=true and provide truststore for server certificate verification.



可以在JDBC的配置里面添加useSSL=false配置使用非SSL连接即可：

jdbc.url=jdbc:mysql://localhost:3306/jeecmsv8?useUnicode=true&characterEncoding=UTF-8&useSSL=false