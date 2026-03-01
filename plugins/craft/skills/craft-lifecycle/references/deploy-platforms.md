# Deploy Platforms Reference

Platform-specific deployment, monitoring, and rollback patterns for common stacks. The release-engineer agent uses this reference to generate tailored recommendations.

---

## Docker

### Deployment
```bash
# Build and tag
docker build -t app:$(git rev-parse --short HEAD) .
docker tag app:$(git rev-parse --short HEAD) app:latest

# Push to registry
docker push registry.example.com/app:$(git rev-parse --short HEAD)

# Deploy (direct)
docker stop app-current && docker rm app-current
docker run -d --name app-current -p 8080:8080 app:$(git rev-parse --short HEAD)
```

### Rollback
```bash
# Revert to previous image
docker stop app-current && docker rm app-current
docker run -d --name app-current -p 8080:8080 app:previous-tag
```

### Monitoring
- Container health checks in Dockerfile: `HEALTHCHECK CMD curl -f http://localhost:8080/health`
- `docker stats` for resource monitoring
- `docker logs -f app-current` for log streaming
- Consider structured logging (JSON) for log aggregation

---

## Docker Compose

### Deployment
```bash
# Pull latest images and restart
docker compose pull
docker compose up -d --remove-orphans

# With build
docker compose up -d --build
```

### Rollback
```bash
# Revert to previous version
git checkout previous-tag
docker compose up -d --build
```

### Monitoring
- `docker compose logs -f service-name`
- Health checks in compose file: `healthcheck.test`, `healthcheck.interval`
- `docker compose ps` for service status

---

## Kubernetes

### Deployment
```bash
# Apply manifests
kubectl apply -f k8s/

# Rolling update
kubectl set image deployment/app app=registry.example.com/app:new-tag

# Watch rollout
kubectl rollout status deployment/app
```

### Rollback
```bash
# Undo last rollout
kubectl rollout undo deployment/app

# Roll back to specific revision
kubectl rollout undo deployment/app --to-revision=2
```

### Monitoring
- `kubectl get pods -w` — Watch pod status
- `kubectl logs -f deployment/app` — Stream logs
- `kubectl top pods` — Resource usage
- Readiness and liveness probes in pod spec
- Consider: Prometheus + Grafana for metrics, Loki for logs

### Key Patterns
- Use rolling update strategy with `maxSurge` and `maxUnavailable`
- Set resource requests and limits
- Use PodDisruptionBudgets for availability
- Namespace isolation for environments

---

## GitHub Actions

### Deployment Pipeline
```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test
      - name: Build
        run: npm run build
      - name: Deploy
        run: |
          # Platform-specific deploy command
```

### Rollback
- Revert the merge commit and push to main
- Or re-run a previous successful workflow on a specific commit
- GitHub Actions > workflow > Re-run jobs

### Monitoring
- GitHub Actions dashboard for pipeline status
- Check annotations and job summaries
- Use `actions/github-script` for deployment status notifications

---

## GitLab CI

### Deployment Pipeline
```yaml
# .gitlab-ci.yml
deploy:
  stage: deploy
  script:
    - echo "Deploy commands here"
  environment:
    name: production
    url: https://app.example.com
  only:
    - main
```

### Rollback
- GitLab Environments > Rollback button
- Or revert commit and re-run pipeline

### Monitoring
- GitLab CI/CD > Pipelines dashboard
- Environment monitoring with Prometheus integration
- GitLab Error Tracking

---

## AWS (ECS / Lambda / Elastic Beanstalk)

### ECS Deployment
```bash
# Update service with new task definition
aws ecs update-service --cluster prod --service app --task-definition app:latest --force-new-deployment

# Watch deployment
aws ecs wait services-stable --cluster prod --services app
```

### Lambda Deployment
```bash
# Update function code
aws lambda update-function-code --function-name app --image-uri registry/app:latest

# With alias for traffic shifting
aws lambda update-alias --function-name app --name prod --function-version $NEW_VERSION
```

### Rollback
- ECS: Update service to previous task definition revision
- Lambda: Point alias back to previous version
- Elastic Beanstalk: `eb deploy --version previous-version-label`

### Monitoring
- CloudWatch Metrics: CPU, Memory, Request Count, Error Rate, Latency (p50, p95, p99)
- CloudWatch Logs: Log groups per service
- CloudWatch Alarms: Threshold-based alerts
- X-Ray: Distributed tracing
- Key metrics: `HTTPCode_Target_5XX_Count`, `HealthyHostCount`, `CPUUtilization`

---

## GCP (Cloud Run / GKE / Cloud Functions)

### Cloud Run Deployment
```bash
# Deploy new revision
gcloud run deploy app --image gcr.io/project/app:tag --region us-central1

# With traffic splitting
gcloud run services update-traffic app --to-revisions=LATEST=100
```

### Rollback
```bash
# Route traffic to previous revision
gcloud run services update-traffic app --to-revisions=previous-revision=100
```

### Monitoring
- Cloud Monitoring: Request count, latency, error rate
- Cloud Logging: Structured log queries
- Error Reporting: Automatic error grouping
- Cloud Trace: Request tracing

---

## Vercel

### Deployment
- Automatic on push to main branch
- Preview deployments on pull requests
- `vercel --prod` for manual production deploy

### Rollback
- Vercel Dashboard > Deployments > Promote previous deployment
- `vercel rollback`

### Monitoring
- Vercel Analytics: Web Vitals, page views
- Vercel Logs: Runtime and build logs
- Edge Function logs and metrics
- Integration with external monitoring (Datadog, Sentry)

---

## Netlify

### Deployment
- Automatic on push to configured branch
- `netlify deploy --prod` for manual deploy

### Rollback
- Netlify Dashboard > Deploys > Publish previous deploy
- Instant rollback (atomic deploys)

### Monitoring
- Netlify Analytics: Page views, bandwidth
- Build logs and deploy logs
- Netlify Functions logs

---

## Fly.io

### Deployment
```bash
fly deploy
fly status
```

### Rollback
```bash
# List releases and rollback
fly releases
fly deploy --image registry.fly.io/app:previous
```

### Monitoring
- `fly logs`
- `fly status` — Instance health
- `fly dashboard` — Metrics UI
- Prometheus metrics endpoint

---

## Railway

### Deployment
- Automatic on push to main
- `railway up` for manual deploy

### Rollback
- Railway Dashboard > Deployments > Rollback
- Redeploy from specific commit

### Monitoring
- Railway Dashboard: CPU, memory, network
- Build and deploy logs
- Custom metrics via integrations

---

## General Monitoring Recommendations

Regardless of platform, monitor these:

### Application Metrics
- **Error rate**: Percentage of requests resulting in errors (target: < 1%)
- **Latency**: p50, p95, p99 response times
- **Throughput**: Requests per second
- **Saturation**: CPU, memory, disk, connection pool usage

### Business Metrics
- **Success rate**: Key user actions completing successfully
- **Conversion funnel**: Drop-off at each step
- **Feature adoption**: Usage of new feature vs. baseline

### Alert Thresholds (starting points)
- Error rate > 5% for 5 minutes → Page on-call
- p99 latency > 2x baseline for 10 minutes → Alert
- CPU > 80% sustained for 15 minutes → Alert
- Memory > 90% → Page on-call
- Health check failing for 2 minutes → Page on-call

### Observability Stack Options
| Tool | Category | Notes |
|------|----------|-------|
| Prometheus + Grafana | Metrics | OSS, widely supported, good for K8s |
| Datadog | Full stack | Commercial, easy setup, expensive at scale |
| New Relic | APM | Good for app performance, free tier available |
| Sentry | Error tracking | Excellent error grouping and context |
| PagerDuty / OpsGenie | Alerting | On-call management and escalation |
| Loki | Logs | Pairs with Grafana, log aggregation |
| Jaeger / Zipkin | Tracing | Distributed tracing, OSS |
