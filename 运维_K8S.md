# 背景信息

以下是对 Kubernetes 中各个组件的详细描述，包括集群、主节点、代理、Pod 和容器等，以及它们之间的关系。

## Kubernetes 组件描述

1. **集群（Cluster）**：
   - Kubernetes 集群是由多个节点组成的集合，负责运行和管理容器化应用。集群通常由一个或多个主节点和多个工作节点组成。

2. **主节点（Master Node）**：
   - 主节点负责管理整个 Kubernetes 集群的状态。它包含多个组件：
     - **API Server**：处理所有的 API 请求，并与集群的其他组件通信。
     - **调度器（Scheduler）**：负责将 Pod 调度到合适的工作节点。
     - **控制管理器（Controller Manager）**：监控集群状态，并确保实际状态与期望状态一致。
     - **etcd**：一个分布式键值存储，用于保存集群的所有数据和状态信息。

3. **工作节点（Worker Node）**：
   - 工作节点是运行实际应用程序的地方，包含以下组件：
     - **Kubelet**：负责管理节点上的 Pod 和容器，确保它们按照定义运行。
     - **Kube Proxy**：负责网络代理和负载均衡，维护 Pod 的网络规则，确保服务的可达性。
     - **容器运行时（Container Runtime）**：用于运行容器的底层软件，如 Docker、containerd 等。

4. **Pod**：
   - Pod 是 Kubernetes 中的基本调度单元，负责管理和运行一个或多个容器。Pod 提供了一个共享的网络和存储环境，使得容器能够高效地协同工作。

5. **容器（Container）**：
   - 容器是在 Pod 内运行的实际应用程序或服务。每个容器都是一个轻量级的、独立的运行环境，包含应用程序及其所有依赖。

## 组件关系图

```
+------------------+
|    Kubernetes    |
|      Cluster     |
+------------------+
        |
        |
+------------------+
|   Master Node    |
|                  |
|  +------------+  |
|  | API Server |  |
|  +------------+  |
|  | Scheduler  |  |
|  +------------+  |
|  | Controller |  |
|  |  Manager   |  |
|  +------------+  |
|  |    etcd    |  |
|  +------------+  |
+------------------+
        |
        |
+------------------+
|   Worker Node    |
|                  |
|  +------------+  |
|  |  Kubelet  |  |
|  +------------+  |
|  | Kube Proxy |  |
|  +------------+  |
|  | Container  |  |
|  |  Runtime   |  |
|  +------------+  |
|                  |
|  +------------+  |
|  |    Pod    |  |
|  |  +------+ |  |
|  |  |Container| |
|  |  +------+ |  |
|  |  |Container| |
|  |  +------+ |  |
|  +------------+  |
+------------------+
```
![image](https://github.com/user-attachments/assets/7ac259d2-44bb-4a1e-a4c9-79b514183079)


## 总结

- **集群** 是 Kubernetes 的整体架构，由多个节点组成。
- **主节点** 负责管理和调度集群中的资源。
- **工作节点** 运行实际的应用程序，包含 Pod 和容器。
- **Pod** 是 Kubernetes 的基本调度单元，管理一个或多个容器。
- **容器** 是 Pod 内运行的实际应用程序，提供轻量级的运行环境。

这些组件和它们之间的关系构成了 Kubernetes 的核心架构，使得容器化应用的管理和编排变得高效和灵活。

# Node相关
## 查看Node信息

```bash
kubectl get nodes
NAME        STATUS   ROLES                         AGE     VERSION
server100   Ready    control-plane,master,worker   6d23h   v1.23.10
server101   Ready    control-plane,master,worker   6d23h   v1.23.10
server102   Ready    worker                        6d23h   v1.23.10
```

# Pod相关
## 查看所有Pod信息
```bash
kubectl get pod  -A
NAMESPACE            NAME                                                            READY   STATUS              RESTARTS         AGE
hg-tenant3cluster1   db-account-create-7lw2z                                         0/1     Completed           0                6d22h
hg-tenant3cluster1   shakespeare-kafka-0                                             1/1     Running             18 (142m ago)    45h
kube-system          calico-kube-controllers-6b5bbdbbcc-jwsz5                        1/1     Running             3 (146m ago)     45h
kube-system          kube-apiserver-server100                                        1/1     Running             4 (146m ago)     6d23h
openebs              openebs-nfs-nfs-provisioner-5c6cfd4795-slz6x                    1/1     Running             5 (146m ago)     6d22h
```
- Completedb 表示这个pod的使命完成了，后面用不到了。
- Running 表示这个pod正在运行

另外，记住这里的记住这里的NAMESPACE，同时在环境变量中设置`k8s_namespace=hg-tenant3cluster1`

## 查看指定NameSpace的Pod
```bash
kubectl get pod -n "$k8s_namespace"
```

## 查看Pod详细信息

```bash
kubectl describe pod shakespeare-kafka-0 -n "$k8s_namespace"
```


输出信息如下：
```
Name:         shakespeare-kafka-0
Namespace:    hg-tenant3cluster1
Priority:     0
Node:         server100/192.168.201.100
Start Time:   Mon, 13 Jan 2025 16:41:08 +0800
Labels:       app.kubernetes.io/component=kafka
              app.kubernetes.io/instance=shakespeare-kafka
              app.kubernetes.io/managed-by=Helm
              app.kubernetes.io/name=kafka
              controller-revision-hash=shakespeare-kafka-787767465d
              helm.sh/chart=kafka-21.4.0
              statefulset.kubernetes.io/pod-name=shakespeare-kafka-0
Annotations:  checksum/jaas-secret: 0cb9c85e2a6ac16f8bca634630a1a74bd59b296f8d567b8cd340c98218488b08
              checksum/scripts: 27f48546c5485d0f3ea545a84469c8b1387b29200e84d67891db2bea140890ae
              cni.projectcalico.org/containerID: 73f6ad603f5ba4054afe39e77a0bd40f12bc3ccb0c6a7e2b6534385ec971faa4
              cni.projectcalico.org/podIP: 10.233.71.62/32
              cni.projectcalico.org/podIPs: 10.233.71.62/32
Status:       Running
IP:           10.233.71.62
IPs:
  IP:           10.233.71.62
Controlled By:  StatefulSet/shakespeare-kafka
Containers:
```

## 重启Pod

```bash
kubectl delete pod shakespeare-kafka-0 -n "$k8s_namespace"

```

# 容器相关

## 查看Pod中容器的日志

```bash
# 查看Kafka容器日志
kubectl logs shakespeare-kafka-0 -n "$k8s_namespace"
```

## 进入容器

```bash
# 先确定pod名称
kubectl get pod -n "$k8s_namespace"|grep shakespeare-mgmt

# 然后进入容器
kubectl exec -it shakespeare-mgmt-77c76c6467-9tgm6 /bin/bash -n "$k8s_namespace"
# 新版kubectrl为：
kubectl exec -it -n "$k8s_namespace" shakespeare-mgmt-77c76c6467-9tgm6 -- /bin/bash

```

# 安装部署相关

## 查看K8S安装日志
```bash
# 先获取安装pod的name
kubectl get pod -n "$k8s_namespace" | grep hg-installer
# 然后获取pod的执行安装日志
kubectl logs hg-installer-57bf8fc946-jrnbw -n "$k8s_namespace"
```

# 服务相关
## 查看服务对应的地址和端口

```bash
kubectl get svc -n "$k8s_namespace"
kubectl get svc -n "$k8s_namespace" | grep kafka
```
![image](https://github.com/user-attachments/assets/0124a6db-d8dd-4e04-a708-a0a34a73200e)

列表中Nodeport类型中，30092，30093和30094这3个端口都是kafka服务端口。（因截图示例中kafka服务POD数为3）

honeyguide事件接入配置kafka：shakespeare-kafka:9094

外部服务连接kafka应该配置nodeport类型节点（kubectl get services -o wide查看服务对外ip）：外部ip:30092,外部ip:30093,外部ip:30094

# 集群相关

## 查看集群资源信息

确保集群中有足够的资源（CPU、内存等）来满足 Pod 的需求。可以使用以下命令查看集群资源使用情况

```bash
kubectl top nodes
kubectl top pods -n "$k8s_namespace"
```

## 重启K8S集群

```bash
# 先主节点
sudo systemctl restart kubelet
sudo systemctl status kubelet
# 再重启工作节点
sudo systemctl restart kubelet
sudo systemctl status kubelet

# 随时查看节点状态
kubectl get nodes

```

## 卸载K8S集群和HoneyGuide
在K8S master节点上执行：
```bash
sh /opt/shakespeare/uninstall.sh
PLAY RECAP ***********************************
server100                  : ok=1    changed=1    unreachable=0    failed=0   
server101                  : ok=1    changed=1    unreachable=0    failed=0   
server102                  : ok=1    changed=1    unreachable=0    failed=0  


=====please exit shell for reinstall[如有需要请务必退出终端后再安装]==========
```

# 参考资料
- [重启docker k8s集群起不来](https://blog.51cto.com/u_16213323/12677154)
- [K8s集群重启与恢复-Node节点启停方式例子解析](https://blog.csdn.net/jimn2000/article/details/142734874)