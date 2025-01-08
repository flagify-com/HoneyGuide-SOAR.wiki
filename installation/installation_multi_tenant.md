# 多租户版本安装
HoneyGuide SOAR支持多租户模式部署，该模式下，大型客户或者集团客户可以在内部部署一套多租户管理系统（HoneyGuide SOAR主系统），然后在内部为不同的下属单位（租户）创建独立的SOAR系统，实现SOAR-as-a-Service。

## 多租户版本架构介绍

HoneyGuide SOAR多租户版本部署的时候，用户需要了解一下知识：

- 部署平台
- 节点
- 租户
- 部署集群

![多租户版本架构]( ../images/multi_tenant_architecture.png)

## 部署租户管理系统

## 部署租户系统

[使用主机安装包部署租户管理系统](installation/installation_multi_tenant_manager_host.md)

[使用Docker安装包部署租户管理系统](installation/installation_multi_tenant_manager_docker.md)

[使用K8S安装包部署租户管理系统](installation/installation_multi_tenant_manager_k8s.md)

### 节点：HoneyGuide自带K8S集群模式部署

[使用HoneyGuide自带K8S集群模式部署多租户](installation/installation_multi_tenant_k8s_embedded.md)

租户管理系统为主机版安装包
租户系统使用K8S集群
K8S集群为HoneyGuide自带安装包

### 节点：使用主机实例部署模式

[使用主机实例部署模式部署多租户](installation/installation_multi_tenant_host.md)

### 客户自有K8S集群部署

[使用客户自有K8S集群部署多租户](installation/installation_multi_tenant_k8s_external.md)