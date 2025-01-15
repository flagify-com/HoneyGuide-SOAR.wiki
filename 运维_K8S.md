# 查看信息

## Node相关
### 查看Node信息

```bash
kubectl get nodes
NAME        STATUS   ROLES                         AGE     VERSION
server100   Ready    control-plane,master,worker   6d23h   v1.23.10
server101   Ready    control-plane,master,worker   6d23h   v1.23.10
server102   Ready    worker                        6d23h   v1.23.10
```

## Pod相关
### 查看所有Pod信息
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

另外，记住这里的记住这里的NAMESPACE

### 查看指定NameSpace的Pod
```bash
kubectl get pod -n hg-tenant3cluster1
```

