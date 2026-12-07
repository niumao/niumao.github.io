---
title: "Kubeadm 部署 Kubernetes 集群（Ubuntu）"
date: 2026-08-31
draft: false
tags: ["kubernetes", "kubeadm", "ubuntu"]
categories: ["TUTORIAL", "CLUSTER"]
author:
  name: "niumao"
  homepage: "https://github.com/niumao"
---

> 适用系统：Ubuntu 26.04 LTS
>

> 全部以 root 执行，无需 sudo
>

> Kubernetes 版本：v1.33.13
>

## 一、系统准备（所有节点）

Ubuntu 26.04 默认使用 cgroup v2；containerd 使用 systemd cgroup 驱动。

```bash
# 关闭 swap
swapoff -a
sed -i '/swap/ s/^/#/' /etc/fstab

# 加载内核模块
cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
modprobe overlay
modprobe br_netfilter

# 内核参数
cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system

# 关闭防火墙（可选）
systemctl disable --now ufw
```

## 二、安装并配置 containerd（所有节点）

```bash
# 可选：停止并禁用自动更新（避免 apt 被占用）
systemctl stop unattended-upgrades
systemctl disable unattended-upgrades

apt-get update
apt-get install -y containerd

mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

systemctl enable --now containerd
```

### 2.1 配置 containerd 的 registry config_path

containerd 2.x 通常使用 `io.containerd.cri.v1.images` 段；containerd 1.x 通常使用 `io.containerd.grpc.v1.cri` 段。只修改对应 registry 段中的 `config_path`。

```bash
mkdir -p /etc/containerd/certs.d
grep -n "config_path" /etc/containerd/config.toml
```

应确保对应段包含：

```toml
config_path = "/etc/containerd/certs.d"
```

### 2.2 设置国内 pause sandbox 镜像

Kubernetes v1.33 使用 pause 3.10.1。中国大陆环境直接使用阿里云镜像，不依赖 `registry.k8s.io` 自动回退。

```bash
grep -n "sandbox" /etc/containerd/config.toml

# 修改 pinned_images 段中的 sandbox 行
sed -i -E "s#(^[[:space:]]*sandbox = ).*#\1'registry.aliyuncs.com/google_containers/pause:3.10.1'#" /etc/containerd/config.toml
```

确认配置：

```bash
grep -n -A2 -B1 "pinned_images" /etc/containerd/config.toml
```

## 三、配置 Kubernetes APT 仓库并安装组件（所有节点）

必须先配置 Kubernetes APT 仓库，再安装 `cri-tools`。`crictl` 由 `cri-tools` 提供。

```bash
apt-get install -y apt-transport-https ca-certificates curl gpg
mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | \
  gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /' | \
  tee /etc/apt/sources.list.d/kubernetes.list

apt-get update
apt-get install -y kubelet kubeadm kubectl cri-tools
apt-mark hold kubelet kubeadm kubectl cri-tools
systemctl enable --now kubelet
```

### 3.1 配置 crictl 使用 containerd

不配置时，`crictl` 会尝试多个已废弃的默认 socket。

```bash
cat > /etc/crictl.yaml <<'EOF'
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF

crictl info
```

## 四、配置镜像源（所有节点）

### 4.1 registry.k8s.io（可选代理）

containerd 的 `hosts.toml` 不是简单的域名替换规则；如果镜像代理失败，`server` 会回退到官方 `registry.k8s.io`，在中国大陆可能长时间超时。因此 kubeadm 初始化时必须使用 `--image-repository` 指定国内仓库。

```bash
mkdir -p /etc/containerd/certs.d/registry.k8s.io
cat > /etc/containerd/certs.d/registry.k8s.io/hosts.toml <<'EOF'
server = "https://registry.k8s.io"

[host."https://registry.aliyuncs.com/google_containers"]
  capabilities = ["pull", "resolve"]
  override_path = true
EOF
```

### 4.2 docker.io（DaoCloud / 腾讯云代理）

```bash
mkdir -p /etc/containerd/certs.d/docker.io
cat > /etc/containerd/certs.d/docker.io/hosts.toml <<'EOF'
server = "https://docker.io"

[host."https://docker.m.daocloud.io"]
  capabilities = ["pull", "resolve"]

[host."https://mirror.ccs.tencentyun.com"]
  capabilities = ["pull", "resolve"]
EOF
```

### 4.3 quay.io（Calico 等镜像）

```bash
mkdir -p /etc/containerd/certs.d/quay.io
cat > /etc/containerd/certs.d/quay.io/hosts.toml <<'EOF'
server = "https://quay.io"

[host."https://quay.m.daocloud.io"]
  capabilities = ["pull", "resolve"]
EOF
```

### 4.4 ghcr.io（可选）

```bash
mkdir -p /etc/containerd/certs.d/ghcr.io
cat > /etc/containerd/certs.d/ghcr.io/hosts.toml <<'EOF'
server = "https://ghcr.io"

[host."https://ghcr.m.daocloud.io"]
  capabilities = ["pull", "resolve"]
EOF
```

### 4.5 重启并验证

```bash
systemctl restart containerd
systemctl restart kubelet

# 中国大陆环境使用完整的国内镜像名测试
crictl pull registry.aliyuncs.com/google_containers/pause:3.10.1
```

不要使用以下地址作为中国大陆环境的主要测试方式：

```bash
crictl pull registry.k8s.io/pause:3.10.1
```

如果该命令卡住，通常是代理失败后回退访问官方仓库。

## 五、初始化 Master 节点

初始化前检查 kubeadm 实际使用的镜像：

```bash
kubeadm config images list --kubernetes-version=v1.33.13
```

中国大陆网络环境使用阿里云镜像仓库：

```bash
kubeadm init \
  --kubernetes-version=v1.33.13 \
  --apiserver-advertise-address=192.168.50.55 \
  --control-plane-endpoint=192.168.50.55:6443 \
  --pod-network-cidr=10.244.0.0/16 \
  --service-cidr=10.96.0.0/12 \
  --cri-socket=unix:///run/containerd/containerd.sock \
  --image-repository=registry.aliyuncs.com/google_containers
```

初始化完成后：

```bash
mkdir -p /root/.kube
cp -f /etc/kubernetes/admin.conf /root/.kube/config
```

## 六、安装网络插件（Calico）

以下使用 Calico v3.31.0。安装前请确认 quay.io 镜像代理可用。

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.0/manifests/calico.yaml
```

如果 Calico 镜像仍无法拉取，需要将 Calico manifest 中的 `quay.io` 镜像改写为可访问的国内镜像源。

## 七、Worker 节点加入集群

在 Master 上获取 join 命令：

```bash
kubeadm token create --print-join-command
```

在 Worker 节点执行输出的命令：

```bash
kubeadm join <master-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

## 八、验证

```bash
kubectl get nodes
kubectl get pods -A
```

所有节点显示 `Ready`、所有 Pod 显示 `Running`，即表示部署成功。

> 注意：Ubuntu 26.04、containerd 版本、Kubernetes v1.33.13 和镜像代理的可用性可能随时间变化。生产环境部署前应先执行 `kubeadm config images list` 和国内镜像拉取测试。
>

卸载：

```bash
kubeadm reset -f

rm -rf ~/.kube
rm -rf /etc/kubernetes
rm -rf /var/lib/etcd
rm -rf /var/lib/kubelet
rm -rf /etc/cni/net.d/

systemctl stop kubelet containerd
systemctl disable kubelet containerd
ip link del
```

Original notes: [Kubeadm Kubernetes Ubuntu](https://app.notion.com/p/Kubeadm-Kubernetes-Ubuntu-3c8cf112ca6781909f8fe65575ed4582?source=copy_link)
