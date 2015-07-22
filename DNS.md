DNS:53--TCP/UDP:在主从服务器通信用tcp协议，953/tcp---rndc
权限：640 root:named 
named-checkconf
named-checkzone "." /var/named/named.ca
named-checkzone "localhost" /var/named/named.localhost. 