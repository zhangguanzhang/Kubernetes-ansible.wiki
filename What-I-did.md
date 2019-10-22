## 全部重构,步骤和kubeadm一样,九成九配置文件和路径一样,因为为了适用多网卡，管理组件扣成了systemd二进制,并且强制bind网卡支持多网卡部署和更细的配置

通过`inventory/hosts`的inventory_hostname写ip来支持在多网卡机器上部署，步骤大致和kubeadm一样，同理路径一样，剧本不让修改证书相关路径。整体步骤可以见我博客 安装过程是参考的[Kubernetes v1.13.12 HA全手动苦工安装教学](https://zhangguanzhang.github.io/2019/03/03/kubernetes-1-13-4)，本项目ansible比博客更详细的配置

## 关于HA
HA是基于VIP,后期可能会增加其他方式,无法用于云上见 https://zhangguanzhang.github.io/2019/03/11/k8s-ha/  (青云除外,的话记得注释掉`setup/tasks/centos.yml`里的NetworkManager那行)

