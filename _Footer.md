# mpmall部署

## 步骤：

1. 配置host

2. 启动MySQL、zookeeper、redis

3. 启动*-service项目

4. 启动gpmall-*项目

   

### 1.配置host

见:[host配置](https://github.com/2227324689/gpmall/wiki/host%E8%AE%BE%E7%BD%AE)

## 2.启动MySQL、zookeeper、redis

### MySQL安装



### zookeeper安装



### redis安装





| OS      | 应用      | 指令                            | 说明             |
| ------- | --------- | ------------------------------- | ---------------- |
| Centos7 | MySQL     | systemctl start  mysqld.service |                  |
| Centos7 | zookeeper | ./zkServer.sh start             | cd到安装目录下   |
| Centos7 | redis     | ./redis-server ../redis.conf    | 使用指定配置启动 |

### 3. 启动*-service项目

略……



### 4. 启动gpmall-*项目

#### gpmall-font项目启动

1. python2.7安装
2. node.js安装
3. 打开项目
4. 配置淘宝镜像

```sh
npm config set registry https://registry.npm.taobao.org
```

1. 执行  

```sh
npm install
```

1. 执行

```sh
npm run dev
```


