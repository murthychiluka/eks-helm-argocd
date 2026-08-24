```text
Step 1: Create a simple Helm chart (demo app)

Let's build a basic Nginx-based Helm chart.


mkdir -p demo-helm-argocd/mychart
cd demo-helm-argocd
helm create mychart

This scaffolds a standard Helm chart structure:

mychart/
  Chart.yaml
  values.yaml
  templates/
    deployment.yaml
    service.yaml
    ...
Simplify values.yaml for the demo:
replicaCount: 2

image:
  repository: nginx
  tag: "1.25"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 50m
    memory: 64Mi
```
```text
create argocd app yaml

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: mychart-demo
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/<your-username>/demo-helm-argocd.git
    targetRevision: main
    path: mychart
    helm:
      valueFiles:
        - values.yaml
      # You can also override values inline:
      #parameters:
        #- name: replicaCount
          #value: "3"

  destination:
    server: https://kubernetes.default.svc
    namespace: demo

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```
```text
ARGOCD CLI
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

verify it installed
argocd version --client
```
```text
HELM Installatiom
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ ./get_helm.sh
helm create mychart
[root@ip-172-31-75-110 demo-helm-argocd]# tree
.
└── mychart
    ├── Chart.yaml
    ├── charts
    ├── templates
    │   ├── NOTES.txt
    │   ├── _helpers.tpl
    │   ├── deployment.yaml
    │   ├── hpa.yaml
    │   ├── httproute.yaml
    │   ├── ingress.yaml
    │   ├── service.yaml
    │   ├── serviceaccount.yaml
    │   └── tests
    │       └── test-connection.yaml
    └── values.yaml
```
```text
You change values.yaml → commit → push to Git → ArgoCD polls Git (every ~3 min by default, or instantly via webhook) → detects the diff → auto-syncs (since you have automated: prune+selfHeal) → live cluster updates.

You never need to run kubectl apply, helm upgrade, or touch the cluster directly — Git is the single source of truth.
```
