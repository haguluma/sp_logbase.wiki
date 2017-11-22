```
[root@spark-master /]# find / -name 'cn_proc.h'
/usr/include/linux/cn_proc.h
[root@spark-master /]# cat /etc/ld.so.conf
include ld.so.conf.d/*.conf
[root@spark-master /]# ls /etc/ld.so.conf.d/
kernel-3.10.0-123.el7.x86_64.conf  mariadb-x86_64.conf
[root@spark-master /]# cat /etc/ld.so.conf.d/kernel-3.10.0-123.el7.x86_64.conf 
# Placeholder file, no vDSO hwcap entries used in this kernel.
[root@spark-master /]# cat /etc/ld.so.conf.d/mariadb-x86_64.conf 
/usr/lib64/mysql
```