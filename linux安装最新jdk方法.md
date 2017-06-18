### 1、按照需要选择不同的版本, 下载bin包
下载地址：http://www.oracle.com/technetwork/java/javase/downloads/

### 2、将下载下来的jdk-8u131-linux-i586.tar.gz文件解压至安装目录（示例解压到/usr/bin/java/目录）
使用如下命令解压（需要root权限）：
tar -zxvf ./jdk-8u131-linux-i586.tar.gz -C /usr/bin/java/
修改文件夹名字，便于记忆
mv /usr/bin/java/jdk1.8.0_131 /usr/bin/java/jdk1.8

### 3、设置JAVA环境变量
编辑/etc/profile文件（对所有用户生效），在文件末尾加上如下内容
export JAVA_HOME=/usr/bin/java/jdk1.8
export JRE_HOME=$JAVA_HOME/jre
export JAVA_BIN=$JAVA_HOME/bin
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib
export PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin

### 4、使设置生效
source /etc/profile

### 5、验证是否安装成功
java -version 查看版本确认是否安装成功


