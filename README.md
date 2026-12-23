# EKS GitOps deployment

Cluster: `hipal-main` in `ap-south-1`. Namespace: `hipal-main`.
API: `api.tempa.space`. Frontend: `client.tempa.space`.

`base/` contains the ECR Deployments and ClusterIP Services.
`environments/production/` is the Argo CD Kustomize path. It contains the
namespace, Let's Encrypt ClusterIssuer, wildcard Certificate, NGINX Ingress,
AWS `SecretStore`, and backend `ExternalSecret`.

MongoDB uses three files: [StatefulSet](environments/production/mongodb-statefulset.yaml)
for one standalone Pod and its EBS claim;
[Service](environments/production/mongodb-service.yaml) for internal DNS; and
[StorageClass](environments/production/mongodb-storageclass.yaml) for EBS CSI.
MongoDB has no username or password. The production Kustomization includes
all three. The backend keeps using its current `MONGODB_URI` until you change
that AWS secret and restart it.

## Backend secret from AWS Secrets Manager

Create an AWS Secrets Manager secret in `ap-south-1` named
`hipal-main/food-backend`. Store a JSON key named `MONGODB_URI` with the
MongoDB connection string as its value. Do not put the value in this repo.

Install External Secrets Operator (ESO) before applying the `SecretStore` or
`ExternalSecret`. Give the ESO controller ServiceAccount an EKS Pod Identity
role permitted to read only this AWS secret. The `SecretStore` uses that
controller identity; the backend Pod does not need AWS credentials.

For an existing cluster, apply and verify the new Secret **before** changing
the backend Deployment:

```bash
kubectl config current-context
kubectl apply -f environments/production/secret-store.yaml
kubectl apply -f environments/production/external-secret.yaml
kubectl -n hipal-main wait --for=condition=Ready externalsecret/food-backend-env-aws --timeout=120s
kubectl -n hipal-main get secret food-backend-env-aws
kubectl apply -f base/server-deployments.yaml
kubectl -n hipal-main rollout status deployment/food-backend
```

The Deployment reads `MONGODB_URI` from the new Kubernetes Secret
`food-backend-env-aws`. Once the rollout and application are healthy, commit
and push these manifest changes. Argo CD's Application tracks
`environments/production` and has automatic sync enabled.

The previous `server-deployment-secret.yaml` contained a plaintext MongoDB
URI and was tracked by Git. Removing the file in a new commit does not remove
it from older commits. Rotate the MongoDB password and handle any published
Git history according to the repository's access and retention requirements.

## Other infrastructure

cert-manager needs EKS Pod Identity permission to edit DNS records in the
`tempa.space` Route 53 hosted zone. The existing NGINX Ingress Controller
serves `api.tempa.space` and `client.tempa.space`; both records point to its
load balancer. Argo CD has its own Certificate and Ingress in `argocd/`.

Build the frontend with `VITE_API_URL=https://api.tempa.space`; Vite embeds
this value during build. The backend allows `https://client.tempa.space` via
`CORS_ORIGIN`. After a later AWS secret rotation, ESO updates the Kubernetes
Secret but existing Pods keep their environment variables until restarted:

```bash
kubectl -n hipal-main rollout restart deployment/food-backend
```
