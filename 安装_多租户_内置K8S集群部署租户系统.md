# 一、前提背景

我们假定您已经通过主机安装包，完成了租户管理系统的安装部署（如果没有，请访问[使用主机安装模式署租户管理系统](安装_多租户_管理系统_主机安装包)）。现在进入租户部署环节。
注意：该部署模式下，不需要客户提供K8S集群，本安装包自己会安装一个K8S集群。

![image](https://github.com/user-attachments/assets/a3989d9f-e85e-43e1-a99b-7d1bdbf0120a)

## 服务器介绍：

- 多租户主管理系统：192.168.201.13
- 租户环境部署节点：
   - 192.168.201.100
   - 192.168.201.101
   - 192.168.201.102

## 机制

多租户主管理系统192.168.201.13，通过自带的租户部署剧本，完成K8S集群的搭建，并在集群上创建租户系统。

- 使用ansible脚本登录节点服务器完成K8S环境安装
- 使用ansible脚本在K8S环境中完成HoneyGuide租户系统安装（容器部署）


# 二、准备工作

## 生成192.168.201.13的SSH密钥文件，并下载到本地

```bash
ssh-keygen
#Generating public/private rsa key pair.
#Enter file in which to save the key (/root/.ssh/id_rsa): 回车
```

然后下载192.168.201.13上的：/root/.ssh/id_rsa到工程师本地电脑中，建议命名为：id_rsa_201_13，稍后网页上传用得上。

## 配置192.168.201.13免密登录节点服务器
```bash
# 设置
ssh-copy-id root@192.168.201.100
ssh-copy-id root@192.168.201.101
ssh-copy-id root@192.168.201.102

# 验证
ssh root@192.168.201.100
ssh root@192.168.201.101
ssh root@192.168.201.102
```

# 三、部署配置

## 3.1 创建服务器节点

访问租户管理系统 https://192.168.201.13， 进入菜单：【Home/租户平台/基础配置/节点管理】，添加3个（至少3个，可以更多）服务器节点。

![image](https://github.com/user-attachments/assets/1c262599-3b06-40e3-8947-f06aad7f95bd)

按照如下参数填写，连续配置三个：
![image](https://github.com/user-attachments/assets/f3402070-0f90-44b7-8db7-f567f8be7d32)

- 编号
- 节点名称
- IP地址：节点服务器的IP地址
- 端口：22
- 用户名：root
- 认证类型：密钥
- 密钥：SSH私钥id_rsa_201_13
- 安装目录:/opt
- 硬件配置：按照实际填写

## 租户安装包版本

通过菜单：【Home/租户平台/基础配置/版本管理】，创建一个版本。

![image](https://github.com/user-attachments/assets/311ce38d-54e1-46bc-a6d6-bcbb73e15a65)

上传正确的租户部署安装包（k8s版本）和License

![image](https://github.com/user-attachments/assets/3704eb52-b6e8-43ed-81cc-0d2f0c45d6a4)

## 新建一个部署平台

通过菜单：【Home/租户平台/基础配置/部署平台】，新建一个部署平台。

平台类型，选择：【节点】（除非客户提供K8S集群，否则默认都是节点类型，意思是HoneyGuide服务自己去节点服务器上安装部署基础服务，包括K8S）

然后在节点中勾选此前创建的3个服务器节点（100，101，102）。

![image](https://github.com/user-attachments/assets/36076c3f-c379-4244-a81e-8a3e98f212c4)


## 新建一个租户

通过菜单【Home/租户平台/租户管理】创建一个新的租户：【租户3】

- 192.168.201.100

![image](https://github.com/user-attachments/assets/1cb66e9b-9d04-4eae-98aa-f53cf0794eca)

如果你希望主管理平台有权限登录租户的平台（适合某些集团客户），可以启用【允许管理员登录】。

根据研发反馈：这里的IP地址从集群中选择一个即可。不同的租户，端口不同。

![image](https://github.com/user-attachments/assets/f9b3f70d-a42c-48a9-866e-6eaf6fa6b4e8)


## 新建租户集群

鼠标选中租户，在右侧点击新建，创建租户的集群。

![image](https://github.com/user-attachments/assets/c1773c0e-d8eb-41a3-873d-14b302783d9e)

集群编号：将来会成为K8S中namespace的一部分，例如：hg-tenant3cluster1
部署版本：选择之前创建的租户安装包版本
部署类型：选择K8S部署
部署平台：选择之前创建的：广州部署平台1


Tips：一个租户可能会有多个集群（多个SOAR），默认创建1个就够用了。

# 四、启动部署

点击【部署】按钮，启动租户环境部署。
![image](https://github.com/user-attachments/assets/0ee03b76-858e-4a33-b174-0dcca37c5f1b)

点击【查看部署执行】按钮，查看部署剧本的执行过程
![image](https://github.com/user-attachments/assets/6a774be0-3c12-487d-9598-2be7283a0a7f)

# 五、部署过程
关注三个节点服务器上的ansible进程。

## HoneyGuide日志查看：
tee -a /var/log/hg/install.log

## K8S安装过程中日志：

执行命令`tail -f /var/log/message`查看日志：

```
Jan  8 15:07:20 centos registry: time="2025-01-08T15:07:20.050903438+08:00" level=info msg="response completed" go.version=go1.11.2 http.request.host=dockerhub.kubekey.local http.request.id=2aa8df2b-4ecd-48f4-abb7-6975f9ee97ea http.request.method=GET http.request.remoteaddr="192.168.201.102:54122" http.request.uri="/v2/kubesphereio/coredns/blobs/sha256:6e1b7c06e42d029dfc534a04575d8e5fbf5044f5030c39b0b1c1aa9e2f8dd76d" http.request.useragent="docker/20.10.8 go/go1.16.6 git-commit/75249d8 kernel/3.10.0-1160.45.1.el7.x86_64 os/linux arch/amd64 UpstreamClient(Docker-Client/20.10.8 \(linux\))" http.response.contenttype="application/octet-stream" http.response.duration=377.173758ms http.response.status=200 http.response.written=13458226
Jan  8 15:07:20 centos registry: 192.168.201.102 - - [08/Jan/2025:15:07:19 +0800] "GET /v2/kubesphereio/coredns/blobs/sha256:6e1b7c06e42d029dfc534a04575d8e5fbf5044f5030c39b0b1c1aa9e2f8dd76d HTTP/1.1" 200 13458226 "" "docker/20.10.8 go/go1.16.6 git-commit/75249d8 kernel/3.10.0-1160.45.1.el7.x86_64 os/linux arch/amd64 UpstreamClient(Docker-Client/20.10.8 \\(linux\\))"
Jan  8 15:07:20 centos registry: time="2025-01-08T15:07:20.053113361+08:00" level=info msg="response completed" go.version=go1.11.2 http.request.host=dockerhub.kubekey.local http.request.id=145571bb-dff8-4b12-8ad2-ef9609d96c2e http.request.method=GET http.request.remoteaddr="192.168.201.101:41742" http.request.uri="/v2/kubesphereio/kube-controller-manager/blobs/sha256:8b999a51abfbcc06a4e2efae29ad8b217f980373bba3de3d75e37ec8b0e2a0a6" http.request.useragent="docker/20.10.8 go/go1.16.6 git-commit/75249d8 kernel/3.10.0-1160.45.1.el7.x86_64 os/linux arch/amd64 UpstreamClient(Docker-Client/20.10.8 \(linux\))" http.response.contenttype="application/octet-stream" http.response.duration=748.329412ms http.response.status=200 http.response.written=28718930
Jan  8 15:07:20 centos registry: 192.168.201.101 - - [08/Jan/2025:15:07:19 +0800] "GET /v2/kubesphereio/kube-controller-manager/blobs/sha256:8b999a51abfbcc06a4e2efae29ad8b217f980373bba3de3d75e37ec8b0e2a0a6 HTTP/1.1" 200 28718930 "" "docker/20.10.8 go/go1.16.6 git-commit/75249d8 kernel/3.10.0-1160.45.1.el7.x86_64 os/linux arch/amd64 UpstreamClient(Docker-Client/20.10.8 \\(linux\\))"
```

![image](https://github.com/user-attachments/assets/ce78f491-296e-4652-af69-cdbe47ad4586)


## 通过K8S中查看HoneyGuide安装日志

```bash
# 先设置正确的namespace
k8s_namespace="hg-tenant3cluster1"
kubectl logs -f $(kubectl get pod -n "$k8s_namespace" | grep hg-install | grep -i running | awk '{print $1}') -n "$k8s_namespace"
```

## 查看K8S Pod信息

在K8S集群服务器上执行：

```bash
[root@centos log]# k8s_namespace="hg-tenant3cluster1"
[root@centos log]# kubectl get pod -n "$k8s_namespace"
NAME                                               READY   STATUS              RESTARTS   AGE
db-account-create-7lw2z                            0/1     Completed           0          43m
hg-installer-67699d5697-qjqs2                      1/1     Running             0          46m
shakespeare-action-d9785bb44-zqfxd                 1/1     Running             0          22m
shakespeare-ai-6f79ff7855-hnbng                    1/1     Running             0          22m
shakespeare-elastic-elasticsearch-coordinating-0   1/1     Running             0          31m
shakespeare-elastic-elasticsearch-data-0           1/1     Running             0          31m
shakespeare-elastic-elasticsearch-ingest-0         1/1     Running             0          31m
shakespeare-elastic-elasticsearch-master-0         1/1     Running             0          31m
shakespeare-executor-5694c4c44c-xg28x              0/1     ContainerCreating   0          2m38s
shakespeare-java-exe-python-5958d6f75b-dkqjl       1/1     Running             0          22m
shakespeare-kafka-0                                1/1     Running             0          34m
shakespeare-mgmt-6d94bdd475-n68ww                  1/1     Running             0          23m
shakespeare-mysql-0                                2/2     Running             0          45m
shakespeare-mysql-data-init-hc64d                  0/1     Completed           0          41m
shakespeare-nodejs-server-9fb54cf64-bb7sk          1/1     Running             0          22m
shakespeare-openapi-78bdbf97f-q8d5v                1/1     Running             0          22m
shakespeare-pre-55f4ff9b7f-pgh56                   1/1     Running             0          22m
shakespeare-report-6cc7b9496b-28zz8                1/1     Running             0          22m
shakespeare-rule-7579477b9c-cpjdj                  1/1     Running             0          22m
shakespeare-rule-mgmt-894d6cd58-mwddw              0/1     ContainerCreating   0          2m36s
shakespeare-static-6d85694f69-8xpr7                1/1     Running             0          22m
shakespeare-zookeeper-0                            1/1     Running             0          35m
```

# 六、补充信息

192.168.200.13的ansible脚本会通过scp将安装文件拷贝到K8S服务器master主机：192.168.200.100:/opt/hg_deploy。然后执行安装。
K8S安装时ansible配置文件在192.168.200.100:/opt/shakespeare/k8s_env/config/ansible_hosts.yaml
docker load -i /opt/hg_deploy/3.27.13.1/shakespeare_3.27.13.1/images/shakespeare-***.tar.gz 表示已经开始在导入镜像了，K8S已经OK。
docker push dockerhub.kubekey.local/honeyguide/shakespeare-**:3.27.13.1_*** 时候挺漫长了，耐心等待

# 七：遇到过的错误

```
etcd health check failed: Failed to exec command: sudo -E /bin/bash -c \"export ETCDCTL_API=2;
export ETCDCTL_CERT_FILE='/etc/ssl/etcd/ssl/admin-server101.pem';
export ETCDCTL_KEY_FILE='/etc/ssl/etcd/ssl/admin-server101-key.pem';
export ETCDCTL_CA_FILE='/etc/ssl/etcd/ssl/ca.pem';
/usr/local/bin/etcdctl --endpoints=https://192.168.201.100:2379,
https://192.168.201.101:2379 cluster-health | grep -q 'cluster is healthy'
Error:  
client: etcd cluster is unavailable or misconfigured; 
error #0: dial tcp 192.168.201.100:2379: connect: connection refused; 
error #1: dial tcp 192.168.201.101:2379: connect: connection refused
error #0: dial tcp 192.168.201.100:2379: connect: connection refused
error #1: dial tcp 192.168.201.101:2379: connect: connection refused: 
Process exited with status 1
12:32:13 CST retry: 

```

K8S master /var/log/message

```
Jan  8 15:54:11 server100 etcd: read-only range request "key:\"/registry/health\" " with result "range_response_count:0 size:5" took too long (222.86325ms) to execute
Jan  8 15:54:11 server100 etcd: read-only range request "key:\"/registry/health\" " with result "range_response_count:0 size:5" took too long (219.783166ms) to execute
Jan  8 15:54:15 server100 etcd: read-only range request "key:\"/registry/leases/kube-system/kube-scheduler\" " with result "range_response_count:1 size:482" took too long (921.267393ms) to execute
Jan  8 15:54:15 server100 etcd: read-only range request "key:\"/registry/health\" " with result "range_response_count:0 size:5" took too long (523.043227ms) to execute
Jan  8 15:54:15 server100 etcd: read-only range request "key:\"/registry/health\" " with result "range_response_count:0 size:5" took too long (445.873066ms) to execute
```