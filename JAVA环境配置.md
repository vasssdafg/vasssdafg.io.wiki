yum -y install java-1.7.0-openjdk.x86_64
yum -y install java-1.7.0-openjdk-devel.x86_64


vi /etc/environment
#写入JAVA_HOME、CLASSPATH
JAVA_HOME=/usr/lib/jvm/open-jdk
CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/jre/lib
PATH=$PATH:$JAVA_HOME/bin
source /etc/environment
echo $JAVA_HOME
java -version