# 安装与升级Python3
## 安装升级Python3 H2##
### 安装升级Python3 H3
注： 安装环境Linux version 2.6.32-642.6.2.el6.centos.plus.x86_64
1. 下载源码 `wget https://www.python.org/ftp/python/3.6.3/Python-3.6.3.tgz`
2. 解压 `tar -xzvf Python-3.6.3.tgz`
3. 安装 cd Python-3.6.3 && make && make install
4. mv /usr/bin/python /usr/bin/python2.6
5. ln -s /usr/local/bin/Python-3.6.3 /usr/bin/python
6. 此时python3 安装完毕 ，yum会无法使用。
`vim  /usr/bin/yum
 把第一行中的#!/usr/bin/python 改成#!/usr/bin/python2.6。至此，centos中python自2.x升级3.x完成
`
其他依赖python2的命令可以同样更新，例如pip。 注： Python3使用pip3