kubectl -n kube-system port-forward --address 0.0.0.0 svc/hubble-ui 12000:80 &
kubectl -n portainer port-forward --address 0.0.0.0 svc/portainer 9443:9443 &
kubectl port-forward -n longhorn-system   svc/longhorn-frontend 8080:80 &
kubectl -n ingress-nginx port-forward --address 0.0.0.0 svc/ingress-nginx-controller 8000:80 &

sudo mount --make-rshared /

echo "=== Verify root mount propagation ==="
findmnt -T / -o TARGET,SOURCE,FSTYPE,PROPAGATION

echo
echo "=== Verify Longhorn path propagation ==="
findmnt -T /var/lib/longhorn -o TARGET,SOURCE,FSTYPE,PROPAGATION

kubectl set env deployment/longhorn-driver-deployer \
  -n longhorn-system \
  KUBELET_ROOT_DIR=/var/lib/kubesolo/kubelet
deployment.apps/longhorn-driver-deployer env updated

helm repo add nvdp https://nvidia.github.io/k8s-device-plugin
helm repo update

helm upgrade --install nvdp nvdp/nvidia-device-plugin \
  --namespace nvidia-device-plugin \
  --create-namespace \
  --version 0.17.1 \
  --set runtimeClassName=nvidia \
  --set nfd.enabled=false

kubectl describe ds nvdp-nvidia-device-plugin   -n nvidia-device-plugin
kubectl get ds nvdp-nvidia-device-plugin   -n nvidia-device-plugin -o yaml
kubectl get events -n nvidia-device-plugin   --sort-by='.lastTimestamp'
helm list -n nvidia-device-plugin
helm get values nvdp -n nvidia-device-plugin --all
helm show values nvdp/nvidia-device-plugin --version 0.17.1   | grep -A35 -B5 -E '^affinity:|nodeAffinity:'
helm upgrade nvdp nvdp/nvidia-device-plugin   --namespace nvidia-device-plugin   --version 0.17.1   --reuse-values   --set affinity=null
kubectl get ds -n nvidia-device-plugin
kubectl get pods -n nvidia-device-plugin -o wide
kubectl logs -n nvidia-device-plugin   -l app.kubernetes.io/name=nvidia-device-plugin
kubectl get nodes -o jsonpath='{.items[0].status.allocatable.nvidia\.com/gpu}{"\n"}'


Helm install of GPU operator

echo "fs.inotify.max_user_instances=8192" | sudo tee -a /etc/sysctl.conf
echo "fs.inotify.max_user_watches=524288" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

kubectl label nodes g1-l0n806003 feature.node.kubernetes.io/pci-10de.present=true --overwrite
kubectl get pods -n gpu-operator
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia \
    && helm repo update
helm install --wait --generate-name \
    -n gpu-operator --create-namespace \
    nvidia/gpu-operator \
    --version=v26.7.3
helm upgrade gpu-operator nvidia/gpu-operator \
  -n gpu-operator \
  --set nfd.enabled=false \
  --set driver.enabled=false \
  --set toolkit.enabled=false \
  --set dcgmExporter.enabled=true \
  --set dcgmExporter.serviceMonitor.enabled=true \
  --set dcgmExporter.serviceMonitor.additionalLabels.release=monitoring
  --set gfd.enabled=false \
  --set migManager.enabled=false \
  --set operator.defaultRuntime=containerd

kubectl get nodes -o json | jq '.items[] | {name: .metadata.name, gpus: .status.allocatable["nvidia.com/gpu"]}'
kubectl get clusterpolicy cluster-policy -o yaml | grep -A 3 -E "driver:|toolkit:|dcgmExporter:|gfd:|devicePlugin:"
kubectl get node g1-l0n806003 -o jsonpath='{.status.allocatable.nvidia\.com/gpu}{"\n"}'
kubectl get node g1-l0n806003 --show-labels | tr ',' '\n' | grep -E "nvidia|pci-10de"
kubectl logs nvidia-device-plugin-daemonset-tn5ff -n gpu-operator -c nvidia-device-plugin-ctr
