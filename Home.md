Welcome to the notes wiki!


https://mythinkpond.com/2016/03/23/centos-7-how-to-open-ports-in-firewalld/


iptables -nL --line-numbers
netstat -tulpn

### add port

> sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent

> sudo firewall-cmd --reload

kafka-manager 9000
zookeeper 2181
 
