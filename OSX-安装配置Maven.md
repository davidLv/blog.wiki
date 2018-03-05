编辑用户根目录下面的.bash_profile，添加如下两个环境变量设置。

export MAVEN_HOME=/Users/user/Documents/Project/apache-maven-3.3.9
export PATH=$PATH:$MAVEN_HOME/bin

退出保存。

控制台执行如下：

source .bash_profile

运行mvn -version会有如下信息：

Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-11T00:41:47+08:00)
Maven home: /Users/user/Documents/Project/apache-maven-3.3.9
Java version: 1.8.0_66, vendor: Oracle Corporation
Java home: /Library/Java/JavaVirtualMachines/jdk1.8.0_66.jdk/Contents/Home/jre
Default locale: zh_CN, platform encoding: UTF-8
OS name: "mac os x", version: "10.10.5", arch: "x86_64", family: "mac"



编辑maven的配置文件settings.xml文件将localRepository注释去掉并配置一个希望保存maven下载jar包的文件夹。