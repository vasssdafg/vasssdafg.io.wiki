升级Python2.7.12

http://www.cnblogs.com/technologylife/p/6242115.html



安装Scrpy

http://www.cnblogs.com/technologylife/p/6642615.html

卸载Scrapy

2
down vote
Look in /usr/local/bin/python2.6/dist-packages or /usr/local/bin/python2.6/site-packages and remove any scrapy directories (and files) you find there. Next time, use "pip install" instead of easy_install, so you can use "pip uninstall" to uninstall.