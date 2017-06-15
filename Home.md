#!/usr/bin/expect -f

set timeout -1
set ip [lrange $argv 0 0]
set password 密码
set password "堡垒机密码"
spawn ssh -p 端口 堡垒机用户@堡垒机IP
expect {
"*yes/no*" { send "yes\r"; exp_continue }
"*assword:*" { send "$password\r"  }

}
expect "*learning*"
send ":"
expect ":"
send "ssh root@$ip\n"
expect {

"*yes/no*" { send "yes\r"; exp_continue }
"*assword:*" { send "$rpassword\r"  }

}
interact

存储为login.sh 到/usr/local/bin路径下,并设置权限为777.

在iterm的profiles中，添加各服务器，在command->login shell ,然后在 Send text at start 中写入：login.sh ip即可
