kubectl exec llama-server-77dc4b89c9-6gdxz   -c llama-server -- nvidia-smi   --query-gpu=name,memory.used,memory.free,utilization.gpu   --format=csv -l 1


The API is accessible inside Kubernetes at:
http://llama-server.default.svc.cluster.local:8090/v1

kubectl port-forward svc/llama-server 8090:8090

curl http://localhost:8090/v1/models | jq

kubectl exec deploy/llama-server -c llama-server -- \
  /app/llama-server --list-devices

kubectl exec deploy/llama-server -c llama-server -- \
  curl -s http://localhost:8090/health

 curl http://localhost:8088/v1/chat/completions   -H 'Content-Type: application/json'   -d '{
    "model": "bartowski/Qwen_Qwen3-4B-Instruct-2507-GGUF:Q4_K_M",
    "messages": [
      {
        "role": "user",
        "content": "Explain newtons first law and the consequence of humans on mars."
      }
    ],
    "max_tokens": 500000000,
    "temperature": 0.7
  }' | jq


# Deployment status
kubectl get pods -l app=llama-server

# Deployment logs
kubectl logs deploy/llama-server -c llama-server

# Model download logs
kubectl logs deploy/llama-server -c download-model

# GPU allocation
kubectl describe pod -l app=llama-server

# Health check
kubectl port-forward svc/llama-server 8090:8090

# Model list
curl http://localhost:8090/v1/models


helm upgrade -i agentgateway-crds \
  oci://cr.agentgateway.dev/charts/agentgateway-crds \
  --create-namespace \
  --namespace agentgateway-system \
  --version v1.2.1 \
  --set controller.image.pullPolicy=Always

# Helm releases
helm list -A | grep -i agentgateway

# Installed chart versions
helm list -n agentgateway-system

# Agentgateway pods and deployments
kubectl get pods,deployments,svc -n agentgateway-system

# Installed CRDs
kubectl get crds | grep agentgateway

# Gateway API resources
kubectl get gateway,httproute -n agentgateway-system

# Agentgateway backends
kubectl get agentgatewaybackend -n agentgateway-system



helm upgrade --install agentgateway-crds \
  oci://cr.agentgateway.dev/charts/agentgateway-crds \
  --namespace agentgateway-system \
  --create-namespace \
  --version 1.7.0

helm upgrade --install agentgateway \
  oci://cr.agentgateway.dev/charts/agentgateway \
  --namespace agentgateway-system \
  --version 1.7.0


helm get values agentgateway \
  -n agentgateway-system -a

To retrieve the actual Helm values, rather than reconstructing them:
helm get values agentgateway \
  -n agentgateway-system -a


helm get values agentgateway-crds \
  -n agentgateway-system -a


To retrieve the rendered Kubernetes manifests:
helm get manifest agentgateway \
  -n agentgateway-system > agentgateway-rendered.yaml


helm get manifest agentgateway-crds \
  -n agentgateway-system > agentgateway-crds-rendered.yaml
