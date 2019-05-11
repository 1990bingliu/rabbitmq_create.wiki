## ubuntu 16.04安装 rabbitmq

1. 下载GPG 公钥

```
# import PackageCloud signing key
wget -O - "https://packagecloud.io/rabbitmq/rabbitmq-server/gpgkey" | sudo apt-key add -
```

2. 添加 signing key
In order to use the repository, add RabbitMQ signing key to apt-key:
```
sudo apt-key adv --keyserver "hkps.pool.sks-keyservers.net" --recv-keys "0x6B73A36E6026DFCA"
```
The key can be downloaded and imported without involving a key server:
```
wget -O - "https://github.com/rabbitmq/signing-keys/releases/download/2.0/rabbitmq-release-signing-key.asc" | sudo apt-key add -
```
This will instruct apt to trust packages signed by that key.

3. 打开apt https 传输
```
sudo apt-get install apt-transport-https
```

4. 添加apt源列表文件

ubuntu18.04版本如下添加
```
sudo tee /etc/apt/sources.list.d/bintray.rabbitmq.list <<EOF
deb https://dl.bintray.com/rabbitmq-erlang/debian bionic erlang
deb https://dl.bintray.com/rabbitmq/debian bionic main
EOF
```

ubuntu16.04 版本如下添加
```
sudo tee /etc/apt/sources.list.d/bintray.rabbitmq.list <<EOF
deb https://dl.bintray.com/rabbitmq-erlang/debian xenial erlang
deb https://dl.bintray.com/rabbitmq/debian xenial main
EOF
```

5. 开始安装rabbitmq
```
sudo apt-get update -y
sudo apt-get install -y rabbitmq-server
```