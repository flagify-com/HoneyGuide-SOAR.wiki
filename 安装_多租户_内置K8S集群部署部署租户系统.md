# 前提背景

我们假定您已经通过主机安装包，完成了租户系统的安装部署。现在进入租户部署环节。

![image](https://github.com/user-attachments/assets/a3989d9f-e85e-43e1-a99b-7d1bdbf0120a)

## 服务器介绍：

- 多租户主管理系统：192.168.201.13
- 租户环境部署节点：
   - 192.168.201.100
   - 192.168.201.101
   - 192.168.201.102

# 准备工作

## 生成192.168.201.13的SSH密钥文件，并下载

```bash
ssh-keygen
#Generating public/private rsa key pair.
#Enter file in which to save the key (/root/.ssh/id_rsa): 回车
```

然后下载192.168.201.13上的：/root/.ssh/id_rsa到工程师本地电脑中，建议命名为：id_rsa_201_13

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


