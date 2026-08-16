# demo-config

Kustomize configuration repo for `demo-service`. ArgoCD watches this repo and syncs changes to the cluster.

## Repo structure

```
demo-config/
├── base/                          # shared base manifests
│   ├── rollout.yaml               # Argo Rollouts canary Rollout
│   ├── service.yaml               # ClusterIP Service
│   ├── postsync-workflow.yaml     # ArgoCD PostSync hook → runs smoke test
│   └── kustomization.yaml
├── overlays/
│   ├── dev/kustomization.yaml     # demo-dev namespace, image tag updated by CI
│   └── prod/kustomization.yaml    # demo-prod namespace, promoted manually
└── argo/
    ├── argocd-apps/               # ArgoCD Application manifests
    ├── argo-events/               # EventSource + Sensor for GitHub webhook
    └── argo-workflows/            # WorkflowTemplate for smoke tests
```

---

## Prerequisites

Before running any commands, start your UTM VM and SSH in (or open a terminal on it directly). Then confirm the cluster is up:

```bash
kubectl cluster-info
kubectl get nodes
```

Also confirm ArgoCD and Argo Workflows are already installed:

```bash
kubectl get pods -n argocd
kubectl get pods -n argo          # or argo-workflows depending on your install
```

---

## One-time cluster setup

Run these commands **once** after the cluster is ready. Replace `YOUR_GITHUB_OWNER` with your GitHub username throughout.

### Step 1 — Namespaces

```bash
kubectl create ns demo-dev
kubectl create ns demo-prod
kubectl create ns argo-events
```

### Step 2 — Install Argo Rollouts

```bash
kubectl create ns argo-rollouts
kubectl apply -n argo-rollouts \
  -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Wait for controller to be ready
kubectl -n argo-rollouts rollout status deploy/argo-rollouts
```

### Step 3 — Install Argo Events

```bash
kubectl apply -f https://github.com/argoproj/argo-events/releases/latest/download/install.yaml

# EventBus is required for Sensors to work
kubectl apply -n argo-events \
  -f https://github.com/argoproj/argo-events/releases/latest/download/eventbus-native.yaml

# Wait
kubectl -n argo-events get eventbus default
```

### Step 4 — RBAC for Argo Events sensor (needed to create Workflows)

```bash
kubectl apply -n argo-events -f - <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: operate-workflow-sa
  namespace: argo-events
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: operate-workflow-role
rules:
  - apiGroups: [argoproj.io]
    resources: [workflows]
    verbs: [create, get, list, watch, update, patch, delete]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: operate-workflow-rolebinding
subjects:
  - kind: ServiceAccount
    name: operate-workflow-sa
    namespace: argo-events
roleRef:
  kind: ClusterRole
  name: operate-workflow-role
  apiGroup: rbac.authorization.k8s.io
EOF
```

### Step 5 — Secrets for Argo Events

Replace `ghp_xxx` with your GitHub PAT (needs `repo` read scope to register webhooks). Replace `my-webhook-secret` with any string — you will enter the same value in the GitHub webhook settings.

```bash
kubectl create secret generic github-access \
  --from-literal=token=ghp_xxx \
  -n argo-events

kubectl create secret generic github-webhook-secret \
  --from-literal=secret=my-webhook-secret \
  -n argo-events
```

### Step 6 — Apply Argo Workflows WorkflowTemplate

```bash
kubectl apply -f argo/argo-workflows/smoke-test-template.yaml
```

### Step 7 — Apply Argo Events manifests

Edit `argo/argo-events/event-source.yaml` and replace `REPLACE_OWNER` with your GitHub username first.

```bash
kubectl apply -f argo/argo-events/event-source.yaml
kubectl apply -f argo/argo-events/sensor.yaml

# Confirm EventSource pod is running
kubectl -n argo-events get pods
```

### Step 8 — Apply ArgoCD Applications

Edit `argo/argocd-apps/demo-dev.yaml` and `demo-prod.yaml`, replace `REPLACE_OWNER` with your GitHub username.

```bash
kubectl apply -f argo/argocd-apps/demo-dev.yaml
kubectl apply -f argo/argocd-apps/demo-prod.yaml

# Confirm apps appear in ArgoCD
kubectl -n argocd get applications
```

### Step 9 — Replace placeholder owner in overlays

Edit both overlay files and replace `REPLACE_OWNER` with your GitHub username:

```bash
# overlays/dev/kustomization.yaml  — change newName line
# overlays/prod/kustomization.yaml — change newName line
```

Commit and push the change to trigger ArgoCD's first sync.

---

## Expose the Argo Events webhook

GitHub needs to reach the EventSource running inside your cluster. Options:

### Option A — ngrok (easiest, no install required on VM)

Run this on your **Mac** (not the VM):

```bash
# Forward to the VM's NodePort (find the port first)
kubectl -n argo-events get svc github-demo-service-eventsource-svc

# Example: if NodePort is 32000 and your VM IP is 192.168.64.10
ngrok http 192.168.64.10:32000
```

Or SSH port-forward from the VM then ngrok locally:

```bash
# On Mac: forward VM's cluster port to localhost
ssh -L 12000:localhost:12000 user@<vm-ip> \
  "kubectl -n argo-events port-forward svc/github-demo-service-eventsource-svc 12000:12000"

# In a second terminal on Mac
ngrok http 12000
```

### Option B — Cloudflare Tunnel (on the VM)

```bash
# Install cloudflared on the VM
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 \
  -o /usr/local/bin/cloudflared && chmod +x /usr/local/bin/cloudflared

# Start tunnel (after port-forwarding the service)
kubectl -n argo-events port-forward svc/github-demo-service-eventsource-svc 12000:12000 &
cloudflared tunnel --url http://localhost:12000
```

### Register the webhook on GitHub

1. Go to `demo-service` repo → **Settings → Webhooks → Add webhook**
2. **Payload URL**: the HTTPS URL from ngrok/cloudflared + `/push`  
   Example: `https://abc123.ngrok-free.app/push`
3. **Content type**: `application/json`
4. **Secret**: the same value you used for `github-webhook-secret` above
5. **Events**: select `Just the push event`

---

## Day-to-day workflow

### Watch a deployment roll out

```bash
# Watch canary progress (install kubectl plugin first: kubectl argo rollouts)
kubectl argo rollouts -n demo-dev get rollout demo-service --watch

# Or just watch pods
kubectl -n demo-dev get pods -w
```

### Watch smoke test after sync

```bash
kubectl -n demo-dev get workflows -w

# Tail logs of the smoke test pod
kubectl -n demo-dev logs -l workflows.argoproj.io/workflow --tail=50 -f
```

### Promote image to prod (manual)

After smoke tests pass in dev, copy the image tag from the dev overlay to the prod overlay:

```bash
# Find the current dev tag
grep newTag overlays/dev/kustomization.yaml

# Edit overlays/prod/kustomization.yaml and set the same newTag
# Then commit and push, then manually sync in ArgoCD:
kubectl -n argocd patch application demo-prod \
  -p '{"operation":{"sync":{"revision":"HEAD"}}}' --type=merge
```

### Check Argo Events received a push

```bash
kubectl -n argo-events get workflows
kubectl -n argo-events logs -l workflows.argoproj.io/workflow --tail=20
```

---

## Argo exam topics covered

| Component | What this scenario exercises |
|-----------|------------------------------|
| **ArgoCD** | Application, auto-sync, prune, selfHeal, PostSync resource hook |
| **Argo Rollouts** | `Rollout` resource, canary `setWeight` + `pause` steps, `readinessProbe` |
| **Argo Workflows** | `WorkflowTemplate`, `workflowTemplateRef`, `steps`, `script` template |
| **Argo Events** | `EventSource` (GitHub webhook), `Sensor`, `EventBus`, `Trigger` |
