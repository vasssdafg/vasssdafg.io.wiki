
git clone git://github.com/ansible/ansible.git --recursive

cd ./ansible

vim /etc/profile
export ANSIBLE_HOME="/root/ansible"
export MANPATH="/root/ansible/docs/man:"
export PATH="/root/ansible/bin:/root/ansible/test/runner:/usr/local/mysql/bin:/usr/local/mysql/bin:/usr/local/mysql/bin:/mnt/jdk1.6.0_30/bin:/mnt/jdk1.6.0_30/jre/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin:/root/bin"
export PYTHONPATH="/root/ansible/lib:"


ansible --version


ssh-keygen 
ssh-copy-id -i ~/.ssh/id_rsa.pub root@分机ip

ansible all -m ping



https://ansible-book.gitbooks.io/ansible-first-book/content/begin/an_zhuang_ansile.html

http://www.jianshu.com/p/07f51970fdde

参考文档：
ansible
http://ansible-tran.readthedocs.io/en/latest/

https://www.the5fire.com/ansible-guide-cn.html

https://ansible-book.gitbooks.io/ansible-first-book/content/architecture/ansible_towerde_jia_gou.html

Ansible入门

http://getansible.com/
