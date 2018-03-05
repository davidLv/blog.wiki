参考官方文档：https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/



自己的安装步骤如下：

tar -xzvf mongodb-osx-ssl-x86_64-3.2.8.tgz

cp -R mongodb /Project/

cd到用户根目录编辑.bash_profile添加如下环境变量:

export MONGODB=/Users/user/Documents/Project/mongodb/bin
export PATH=$PATH:$MONGODB

source .bash_profile



设置dbpath：

./mongod --dbpath /Users/david/Documents/Project/mongodb/data/db



启动mongodb:

./mongo