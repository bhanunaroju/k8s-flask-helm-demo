# k8s-flask-helm-demo
A small Flask app deployed to Kubernetes with plain YAML, then Helm,
probes and autoscaling. Built step by step over 7 days.
## Tools
Docker · kind · kubectl · Helm (coming)
## Run locally
 kind create cluster --config kind/cluster.yaml
 kubectl get nodes
 kubectl apply -f k8s/
## Clean up
 kind delete cluster --name devops-lab
## Progress
- [x] Day 1 – kind cluster, Pods (get / describe / logs / exec)
- [ ] Day 2 – Dockerize Flask app, Deployment + Service
