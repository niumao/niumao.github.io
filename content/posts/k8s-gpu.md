---
title: "K8s GPU 节点部署指导文档"
date: 2026-08-31
draft: false
tags: ["kubernetes", "gpu"]
categories: ["TUTORIAL", "CLUSTER"]
author:
  name: "niumao"
  homepage: "https://github.com/niumao"
---

集群信息：控制节点 `mgmt-01`，GPU 节点如 `gpu-4060-01`（驱动已装，`nvidia-smi` 可用）。监控栈：`kube-prometheus-stack`（release 名 `prom`，命名空间 `monitoring`）。

整体链路：**驱动 → Container Toolkit → containerd runtime → RuntimeClass → Device Plugin → （可选）dcgm-exporter 监控**。

## 一、推荐方式：GPU Operator 一键部署（多机场景首选）

多台 GPU 节点时不要逐台手动装 toolkit/device-plugin，统一用 Helm 装 GPU Operator，自动完成 toolkit 安装、runtime 配置、device-plugin、dcgm-exporter 部署，并通过 Node Feature Discovery 自动打标。

```bash
# 1. 添加仓库
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update

# 2. 安装（节点已有驱动，driver.enabled=false）
helm upgrade -i gpu-operator nvidia/gpu-operator \
  --namespace gpu-operator --create-namespace \
  --set driver.enabled=false \
  --set toolkit.enabled=true \
  --set devicePlugin.enabled=true \
  --set dcgmExporter.enabled=true \
  --set dcgmExporter.serviceMonitor.enabled=true \
  --set dcgmExporter.serviceMonitor.additionalLabels.release=prom
```

新增 GPU 节点只需接入集群，无需其他手动操作，Operator 会自动识别并配置。

> RuntimeClass 也无需手动创建：Operator 会自动生成 `nvidia`（及新版本的 `nvidia-cdi` 等），并默认把 nvidia runtime 设为 containerd 默认 runtime，Pod 一般不用显式声明 `runtimeClassName`。这一点与下面手动方式（需要自己建 RuntimeClass）不同。
>

> 节点标签也无需手动打：Operator 默认一并部署 Node Feature Discovery (NFD)，会自动检测 GPU 硬件并打上 `nvidia.com/gpu.present=true` 等标签，无需像手动方式那样提前 `kubectl label`。
>

验证：

```bash
kubectl get pods -n gpu-operator
kubectl describe node <节点名> | grep -A5 "Allocatable:"
```

---

## 二、手动方式（单机 / 需要精细控制时）

### 0. 节点打标签（mgmt-01 执行）

```bash
kubectl label node gpu-4060-01 nvidia.com/gpu.present=true
kubectl get nodes -l nvidia.com/gpu.present=true
```

### 1. 装驱动（GPU 节点执行，若未装）

```bash
apt install -y nvidia-driver-535 nvidia-utils-535
nvidia-smi   # 验证

# 若提示需禁用 nouveau：
cat > /etc/modprobe.d/blacklist-nouveau.conf << 'EOF'
blacklist nouveau
options nouveau modeset=0
EOF
update-initramfs -u
reboot
```

### 2. 装 NVIDIA Container Toolkit（GPU 节点执行）

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

apt-get update && apt-get install -y nvidia-container-toolkit
```

### 3. 配置 containerd（GPU 节点执行）

```bash
nvidia-ctk runtime configure --runtime=containerd --set-as-default
systemctl restart containerd

# 验证（新版 containerd v3 写入的是 conf.d 下的独立文件，不是主 config.toml）
cat /etc/containerd/conf.d/99-nvidia.toml
```

> 该命令会生成/更新 `/etc/containerd/conf.d/99-nvidia.toml`（drop-in 配置，自动与主配置合并）。带 `--set-as-default` 时文件里会有 `default_runtime_name = "nvidia"`，即容器默认都走 nvidia runtime；卸载时用 `--set-as-default=false` 重新生成同一文件可去掉默认项（见第七节）。若是旧版本 containerd（无 conf.d 支持），配置会直接写入 `/etc/containerd/config.toml`。
>
> containerd v3（新版本）实际写入的是 drop-in 文件 `/etc/containerd/conf.d/99-nvidia.toml`（自动与主配置合并），不一定在 `/etc/containerd/config.toml` 里能直接看到，验证时两个文件都可以查一下：`grep -A5 "runtimes.nvidia" /etc/containerd/conf.d/99-nvidia.toml`。
>

### 4. 创建 RuntimeClass（mgmt-01 执行）

```bash
kubectl apply -f - <<EOF
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: nvidia
handler: nvidia
EOF

kubectl get runtimeclass
```

### 5. Helm 部署 Device Plugin（mgmt-01 执行）

⚠️ `--set nodeSelector."xxx"=true` 会被 Helm 推断成布尔值，报错 `cannot unmarshal bool into ... string`。**必须用 `--set-string`，或写 values.yaml。**

方式 A：命令行

```bash
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin
helm repo update

helm upgrade -i nvdp nvdp/nvidia-device-plugin \
  --namespace nvidia-device-plugin --create-namespace \
  --set runtimeClassName=nvidia \
  --set-string nodeSelector."nvidia\.com/gpu\.present"=true
```

方式 B：values.yaml（推荐）

```bash
cat > nvdp-values.yaml <<EOF
runtimeClassName: nvidia
nodeSelector:
  nvidia.com/gpu.present: "true"
EOF

helm upgrade -i nvdp nvdp/nvidia-device-plugin \
  --namespace nvidia-device-plugin --create-namespace \
  -f nvdp-values.yaml
```

验证：

```bash
kubectl get pods -n nvidia-device-plugin -o wide
kubectl describe node gpu-4060-01 | grep -A5 "Allocatable:"
# 应看到 nvidia.com/gpu: 1
```

### 6. Helm 部署 dcgm-exporter（监控，mgmt-01 执行）

```bash
helm repo add gpu-helm-charts https://nvidia.github.io/dcgm-exporter/helm-charts
helm repo update

helm upgrade -i dcgm-exporter gpu-helm-charts/dcgm-exporter \
  --namespace monitoring \
  --set runtimeClassName=nvidia \
  --set-string nodeSelector."nvidia\.com/gpu\.present"=true \
  --set serviceMonitor.enabled=true \
  --set serviceMonitor.additionalLabels.release=prom
```

> `additionalLabels.release=prom` 必须加，Prometheus Operator 默认只抓带 `release: prom` 标签的 ServiceMonitor。
>

验证：

```bash
kubectl get pods -n monitoring -l app.kubernetes.io/name=dcgm-exporter -o wide
kubectl port-forward -n monitoring svc/dcgm-exporter 9400:9400
curl localhost:9400/metrics | grep DCGM_FI_DEV_GPU_UTIL
```

### 7. 确认 Prometheus 已抓取

```bash
kubectl get servicemonitor -n monitoring | grep dcgm
```

Prometheus UI → Status → Targets 搜 `dcgm`，应为 UP；或查询 `up{job=~".*dcgm.*"}`。

### 8. Grafana 看板

Dashboards → Import → ID `12239`（NVIDIA DCGM Exporter Dashboard）→ 数据源选现有 Prometheus。

---

## 三、Pod 使用 GPU 示例

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-test
spec:
  runtimeClassName: nvidia   # 手动方式必须加；GPU Operator 方式可省略
  containers:
  - name: cuda
    image: nvidia/cuda:12.2.0-base-ubuntu22.04
    command: ["nvidia-smi"]
    resources:
      limits:
        nvidia.com/gpu: 1
```

```bash
kubectl apply -f gpu-test.yaml
kubectl logs gpu-test
```

---

## 四、完整验证清单

```bash
# 节点上
nvidia-smi
ls /var/lib/kubelet/device-plugins/   # 应有 nvidia-gpu.sock

# K8s 层面
kubectl get nodes -o json | jq '.items[] | select(.metadata.name=="gpu-4060-01") | .status.capacity'
# 应看到 "nvidia.com/gpu": "1"
```

`runtimeClassName: nvidia` 验证对比：

```bash
kubectl run test-no-gpu --image=nvidia/cuda:12.4.0-base-ubuntu22.04 --restart=Never -- sleep 3600
kubectl exec -it test-no-gpu -- nvidia-smi   # 报错

kubectl run test-with-gpu --image=nvidia/cuda:12.4.0-base-ubuntu22.04 --restart=Never \
  --overrides='{"spec":{"runtimeClassName":"nvidia"}}' -- sleep 3600
kubectl exec -it test-with-gpu -- nvidia-smi   # 正常输出

kubectl delete pod test-no-gpu test-with-gpu
```

---

## 五、已知坑汇总

| 问题 | 原因 | 解决 |
| --- | --- | --- |
| `--set nodeSelector.xxx=true` 报 unmarshal bool 错误 | Helm 把 true 推断为布尔值，字段要求字符串 | 用 `--set-string`，或 values.yaml 中加引号 `"true"` |
| device-plugin/dcgm-exporter 调度到非 GPU 节点报错 | 没有 nodeSelector 限制 | 先打 `nvidia.com/gpu.present=true` 标签，再用 nodeSelector 限定 |
| GPU 资源未出现在节点 Allocatable | toolkit 未装好或 containerd runtime 未配对 | 回查步骤 1、2，`systemctl status containerd` |
| Prometheus 抓不到 dcgm 指标 | ServiceMonitor 缺少 `release: prom` 标签 | 加 `serviceMonitor.additionalLabels.release=prom` |
| 容器内看不到 GPU / nvidia-smi 报错 | 未声明 `runtimeClassName: nvidia` | Pod spec 中显式加上（GPU Operator 方式下可省） |

---

## 六、方式选择建议

- **单机 / 需要逐项控制细节** → 用第二节手动方式。
- **多机 / 后续会扩容 GPU 节点** → 直接用第一节 GPU Operator（Helm 一键部署），新节点接入后自动完成 toolkit、runtime、device-plugin、dcgm-exporter 全套配置，无需逐台操作。

---

## 七、手动方式卸载

按依赖反向卸载，驱动一般不用卸（除非要彻底清干净）。

```bash
# 1. 卸载监控
helm uninstall dcgm-exporter -n monitoring

# 2. 卸载 Device Plugin
helm uninstall nvdp -n nvidia-device-plugin
kubectl delete namespace nvidia-device-plugin

# 3. 删除 RuntimeClass
kubectl delete runtimeclass nvidia
```

### 还原 containerd 配置（GPU 节点上执行）

```bash
nvidia-ctk runtime configure --runtime=containerd --set-as-default=false
systemctl restart containerd
```

> containerd v3（新版本）配置是写到 `/etc/containerd/conf.d/99-nvidia.toml`（drop-in 目录，自动和主配置合并），不再直接改 `/etc/containerd/config.toml`。`set-as-default=false` 只是把 nvidia 注册为**可选** runtime、默认还是 runc；不需要 nvidia runtime 残留的话可以直接删掉这个文件再重启：
>
> ```bash
> rm /etc/containerd/conf.d/99-nvidia.toml
> systemctl restart containerd
> ```
>
> 验证默认 runtime 是 runc：`crictl info | grep -A3 defaultRuntimeName`
>

### 可选：卸载 Container Toolkit（GPU 节点上执行）

```bash
apt-get remove --purge -y nvidia-container-toolkit nvidia-container-toolkit-base libnvidia-container-tools libnvidia-container1
```

### 可选：去掉节点标签

```bash
kubectl label node gpu-4060-01 nvidia.com/gpu.present-
kubectl label node h3060 nvidia.com/gpu.present-
```

### 可选：卸载驱动（不再使用 GPU 时才需要）

```bash
apt-get remove --purge -y 'nvidia-*'
reboot
```

### 验证清干净

```bash
kubectl get ds -A | grep -E "nvdp|dcgm"
kubectl get runtimeclass
kubectl get ns | grep nvidia
```

三条都应无结果（namespace 删除可能需要等几十秒）。清理完成后可直接切换到 GPU Operator 方式安装，不会冲突。

Original notes: [K8s GPU](https://app.notion.com/p/K8s-GPU-3d8cf112ca67800d898bc1e0cfdbf0de?source=copy_link)
