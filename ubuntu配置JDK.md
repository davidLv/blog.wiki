vi /etc/environment 或者 vi /etc/profile

添加如下配置：

export JAVA_HOME=/home/david/Project/jdk1.8.0_102
export JRE_HOME=/home/david/Project/jdk1.8.0_102/jre
export CLASSPATH=.:$CLASSPATH:$JAVA_HOME/lib:$JRE_HOME/lib
export PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin



然后执行

source /etc/profile 或者 source /etc/environment