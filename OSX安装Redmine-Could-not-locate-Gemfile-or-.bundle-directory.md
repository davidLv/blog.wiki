gem install bundler

扫行bundle install --without development test报如下错误：
Could not locate Gemfile or .bundle/ directory

原因是因为没有cd到含有Gemfile的文件夹执行如上的命令。