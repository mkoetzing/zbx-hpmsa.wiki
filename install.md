on zabbix server:

`[root@server ~]# yum install python3-requests`

if following error comes up:

`/usr/bin/env: ‘python3\r’: No such file or directory`

edit zbx-hpmsa.py in vim/vi

`:set ff=unix`
`:wq `
