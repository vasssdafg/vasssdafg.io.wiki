下载和安装的公共签名密钥：

rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch


cat > /etc/yum.repos.d/elasticsearch.repo

  [elasticsearch-5.x]
name=Elasticsearch repository for 5.x packages
baseurl=https://artifacts.elastic.co/packages/5.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md

sudo yum install elasticsearch