### 常用命令

service rabbitmq-server start    # 启动
service rabbitmq-server stop     # 停止
service rabbitmq-server restart  # 重启


### rabbitmqctl 常用指令
* 查看用户列表 `sudo rabbitmqctl list_users`
* 新增用户 `sudo rabbitmqctl add_user <username> <password>`
* 设置用户权限标签 `sudo rabbitmqctl set_user_tags <username> administrator`
