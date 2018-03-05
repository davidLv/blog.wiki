首先要先将系统设置->软件和更新->下载自 这个项的源设置成可用的源

然后用ctrl+alt+t调出终端并cd到解压好的QQ目录下并执行以下：

          sudo dpkg -i wine-qqintl_0.1.3-2_i386.deb

如果出现依赖错误，执行下面进行依赖修复
          sudo apt-get install -f

执行完以后再次运行以下：

          sudo dpkg -i wine-qqintl_0.1.3-2_i386.deb 
          sudo dpkg -i ttf-wqy-microhei_0.2.0-beta-2_all.deb 
          sudo dpkg -i fonts-wqy-microhei_0.2.0-beta-2_all.deb 