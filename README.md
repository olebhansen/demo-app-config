# demo-app-config

Deployment config (kustomize) for [demo-app], consumed by ArgoCD via the
`workloads` app-of-apps master.

```
base/                 Deployment + Service + HTTPRoute (cluster-agnostic)
overlays/test/        namespace demo-app, image tag (CI-bumped), hello.test.apps.eigro.com
overlays/prod/        namespace demo-app, image tag (manual promotion), hello.prod.apps.eigro.com
```

- **test** `newTag` is bumped automatically by demo-app's CI on every push to main.
- **prod** `newTag` is bumped **manually** — that commit is the promotion gate
  (set it to a tag CI already built and pushed for test).
