yum -y install java-1.7.0-openjdk.x86_64

yum -y install java-1.7.0-openjdk-devel.x86_64

centOS上JDK默认安装路径为/usr/lib/jvm


vi /etc/profile

#写入JAVA_HOME、CLASSPATH

JAVA_HOME=/usr/lib/jvm/open-jdk

CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/jre/lib

PATH=$PATH:$JAVA_HOME/bin


source /etc/profile   #生效

echo $JAVA_HOME


java -version