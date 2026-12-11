# Currency Converter

## What it does

A small HTTP service that converts money between currencies. Exchange rates are
hard-coded (not live), so the service needs no internet and no API keys.

Written in Python 3. The only dependency is prometheus-client.

```bash
pip install -r requirements.txt
```

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| GET | `/` | Greeting |
| GET | `/healthz` | `{"status": "ok"}` — health check |
| GET | `/rates` | All rates relative to KZT |
| GET | `/convert?from=USD&to=KZT&amount=100` | Conversion result (`to` defaults to KZT) |
| GET | `/metrics` | Prometheus metrics: `http_requests_total`, `http_request_duration_seconds` |

Supported currencies: KZT, USD, EUR, RUB, CNY. Unknown currency or a bad
amount returns `400`, an unknown path returns `404`.

## How to run

```bash
scripts/run.sh
```

## Port

The service listens on the port given in the `PORT` environment variable,
and on **8080** if it is not set:

```bash
PORT=9000 scripts/run.sh
curl "localhost:9000/convert?from=USD&amount=100"
```

## How to test

```bash
scripts/test.sh
```

Prints a summary line like `TESTS: 5/5` and exits 0 when all tests pass.

## How it gets built
 
Every push to `main` runs `.github/workflows/ci.yml`: tests, then build, smoke
test, Trivy scan, and push to
`ghcr.io/dina-bekenova/currencyconverter:<full commit SHA>`.
A pull request only runs the tests; it never publishes. CI never deploys.

## How to deploy
 
Argo CD (`argocd/application.yaml`) follows the `main` branch, folder `k8s/`,
and syncs it into the `default` namespace with `prune` and `selfHeal`.
 
Once per cluster:

```bash
kubectl create secret generic app-secret --from-literal=API_KEY=<value>  
kubectl apply -n argocd -f argocd/application.yaml
```

A deploy is a commit: put the new image's full SHA in `k8s/deployment.yaml`
(`image: ghcr.io/dina-bekenova/currencyconverter:<SHA>`), open a pull request,
merge it. Argo CD applies it within three minutes. Check:

```bash
kubectl -n argocd get application currency    # Synced  Healthy
kubectl get pods                              # 2/2 Running, Ready
```

## Rollback

Argo CD deploys what is on the `main` branch, from the `k8s` folder.
To roll back, undo the commit that deployed the bad version, with a new commit:

    git log --oneline -- k8s
    git revert <commit> 
    git push

Argo CD deploys the previous version within three minutes. Do not use
`kubectl rollout undo`: self-heal would put the bad version back.

## Infrastructure (Terraform)
 
`infra/` runs the same image as a Docker container on a laptop:
 
```bash
cd infra
terraform init
terraform plan
terraform apply
curl localhost:8080/healthz
terraform destroy
```
 
## Monitoring
 
```bash
docker compose -f monitoring/compose.yaml up -d --build
```
 
Prometheus on http://localhost:9090, Grafana on http://localhost:3000 with the
dashboard from `dashboards/currency.json` (requests per second, 5xx share,
latency p95, is it up). In the cluster, the Pod template carries
`prometheus.io/scrape`, `port` and `path` annotations, so a cluster Prometheus
finds the Pods.
