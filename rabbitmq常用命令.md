### 常用命令

service rabbitmq-server start    # 启动
service rabbitmq-server stop     # 停止
service rabbitmq-server restart  # 重启

### rabbitmqctl 用户常用指令
* 查看用户列表 `sudo rabbitmqctl list_users`
* 新增用户 `sudo rabbitmqctl add_user <username> <password>`
* 设置用户权限标签 `sudo rabbitmqctl set_user_tags <username> administrator`
* 删除用户 `sudo rabbitmqctl delete_user <username>`
* 修改用户的密码 `sudo rabbitmqctl change_password <username> <newpassword>`
* 为用户赋权

```
// 使用户user1具有vhost1这个virtual host中所有资源的配置、写、读权限以便管理其中的资源
// sudo rabbitmqctl  set_permissions  -p  VHostPath  User  ConfP  WriteP  ReadP
sudo rabbitmqctl  set_permissions -p <vhostName> <username> '.*' '.*' '.*' 


// 查看权限
sudo rabbitmqctl list_user_permissions <username>

sudo rabbitmqctl list_permissions -p <vhostName>

// 清除权限
sudo rabbitmqctl clear_permissions [-p VHostPath] User
```

### rabbitmqctl 虚拟机常用指令
* 查看虚拟机列表 `sudo rabbitmqctl list_vhosts`
* 添加一个虚拟主机 `sudo rabbitmqctl add_vhost`
* 查看指定虚拟主机下的权限 `sudo rabbitmqctl list_permissions -p <vhostName>`
* 删除一个虚拟主机 `rabbitmqctl delete_vhost <vhostName>`
