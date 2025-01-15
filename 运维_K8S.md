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

# 集群相关

## 查看集群资源信息

确保集群中有足够的资源（CPU、内存等）来满足 Pod 的需求。可以使用以下命令查看集群资源使用情况

```bash
kubectl top nodes
kubectl top pods -n "$k8s_namespace"
```
