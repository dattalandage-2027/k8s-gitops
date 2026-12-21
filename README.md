# Manual EKS deployment

Cluster: `hipal-main` in `ap-south-1`. Namespace: `hipal-main`.
API: `api.tempa.space`. Frontend: `client.tempa.space`.

`base/` contains the ECR Deployments and ClusterIP Services. `environments/production/` contains the namespace, Let's Encrypt ClusterIssuer, wildcard Certificate, NGINX Ingress, and a manual backend Secret template. Replace the MongoDB URI placeholder in `server-deployment-secret.yaml` locally and never commit the real value. `secret-store.yaml` is for a later External Secrets Operator setup.

Install cert-manager and an NGINX controller with IngressClass `nginx` first. The cert-manager ServiceAccount needs an EKS Pod Identity IAM role that can edit the `tempa.space` public Route 53 zone for DNS-01 validation. The Certificate remains Pending until that role is configured. Both DNS names must point to the NGINX LoadBalancer. Before deploying the backend, create Kubernetes Secret `food-backend-env` with key `MONGODB_URI`. Never commit its value.

From this repository:

```bash
kubectl config current-context
kubectl get nodes
kubectl apply -f environments/production/namespace.yaml
kubectl apply -f environments/production/cert-manager-issuer.yaml
kubectl apply -f environments/production/wildcard-tempa-certificate.yaml
kubectl -n hipal-main get certificate
kubectl apply -f environments/production/server-deployment-secret.yaml
kubectl -n hipal-main apply -f base/server-services.yaml
kubectl -n hipal-main apply -f base/client-services.yaml
kubectl -n hipal-main apply -f base/server-deployments.yaml
kubectl -n hipal-main apply -f base/client-deployments.yaml
kubectl apply -f environments/production/ingress-srv.yaml
kubectl -n hipal-main get pods,services,ingress,certificate
```

Build the frontend image with `VITE_API_URL=https://api.tempa.space`; Vite embeds this URL during build. The backend allows `https://client.tempa.space` through `CORS_ORIGIN`. Pushing a new `*-latest` image does not restart Pods. After a push, run `kubectl -n hipal-main rollout restart deployment/food-backend` or `deployment/food-frontend` as appropriate.

For Argo CD later, use `environments/production` as the Kustomize application path.
