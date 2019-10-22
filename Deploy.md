## 谨慎用法
在`Kubernetes-ansible`里
* 01-setup.yml
运行`ansible-playbook 01-setup.yml`
该步骤会设置基础设置+安装时间同步并重启生效，有些系统自带`dnsmasq`，这里出现`Could not find rhe request service dnsmasq`忽略。喜欢测试最新内核的人可以带上` -e 'kernel=true'`会升级到最新的内核。执行完后再连上去在剧本目录运行`ansible all -m ping`看看连通性
* 02-docker.yml
运行`ansible-playbook 02-docker.yml` 
根据`group_vars/all.yml`里`docker.version`从aliyun使用yum模块安装docker-ce，如果出现错误可以再来一次，单独为某个节点安装可以运行`ansible-playbook 02-docker.yml -e 'run=172.16.1.10'`，这个也可以为非k8s以外的机器安装docker
* 03-get-binaries.sh
这步不是剧本,手动运行`bash 03-get-binaries.sh all`: 通过docker下载k8s和etcd的二进制文件还有cni插件,觉得不信任可以自己其他方式下载,cni压缩包放剧本目录，二进制文件放/usr/local/bin/.如果是运行剧本机器不是第一个master节点，可以利用上面02的`-e 'run=localhost'`安装完docker然后这步利用docker下载相关文件或者请自行下载相关文件到`/usr/local/bin`
* 04-tls.yml
运行`ansible-playbook 04-tls.yml` 
生成证书和管理组件的kubeconfig,kubeconfig生成依赖kubectl命令,此步确保已经下载有kubectl.
 * 05-etcd.yml
运行`ansible-playbook 05-etcd.yml` 
部署etcd,etcd可以非master上跑,按照格式设置好ansible的hosts文件即可. 另外要注意3.3开始配置文件里的`auto-compaction-retention`值类型从int更改为string了。
生成alias别名脚本存放在目录`/etc/profile.d/etcd.sh`,命令为`etcd_v2`和`etcd_v3`方便操作etcd,etcd成员机器上的脚本目录有etcd_cron.sh备份脚本生成。可以复制相关证书在etcd以外的机器上去备份,用法-c保留几个备份，-d指定备份目录
 * 06-HA.yml
运行`ansible-playbook 06-HA.yml` 
keepalived+haproxy, haproxy七层去check apiserver, 四层代理+VIP来高可用 https://zhangguanzhang.github.io/2019/03/11/k8s-ha/
 * 07-master.yml
运行`ansible-playbook 07-master.yml` 
master管理组件,检测apiserver端口那个`curl -sk https://master[0]:6443/healthz`的uri模块写法不知道是不是没调对经常报错,测试apiserver端口这步会出现带有`...ignoring`报错请忽略,执行完运行下`kubectl get cs`有输出就不用管。另外v1.14.x与v1.15.x有个已知bug不影响使用,见 https://zhangguanzhang.github.io/2019/10/21/k8s-v1.14-v1.15-fix-issue/
 * 08-bootstrap.yml
运行`ansible-playbook 08-bootstrap.yml` 
生成bootstrap文件给kubelet注册用
 * 09-node.yml
运行`ansible-playbook 09-node.yml` 
kubelet,执行完后看看`kubectl get node`有没有，没有就debug,如何debug见 https://github.com/zhangguanzhang/Kubernetes-ansible/wiki/systemctl-running-debug
 * 10-addon.yml
运行`ansible-playbook 10-addon.yml`
kube-proxy,flannel,coredns.metrics-server flannel二进制跑请运行前下载二进制文件`bash get-binaries.sh flanneld`,否则提前拉取镜像使用命令拉取`ansible Allnode -m shell -a 'curl -s https://zhangguanzhang.github.io/bash/pull.sh | bash -s -- quay.io/coreos/flannel:v0.11.0-amd64'`, flanneld错误的话请把debug错误信息到issue里
## 勇者部署
* 运行完01和02以及`03-get-binaries.sh`后执行`ansible-playbook deploy.yml`