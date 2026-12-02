# gitops-infra

Infra repo of the GitOps demo (example content).

- `apps/services-appsets/`: Helm chart that generates the AppProjects and ApplicationSets. Values: `values.yaml`, `systems.yaml`, `teams.yaml`, and one overlay per Argo CD instance (`values-nonprod.yaml`, `values-prod.yaml`).
- `apps/bootstrap/`: applied once per Argo CD instance.
- `templates-charts/`: in-repo charts (`microservice`, `namespace`).
- `namespaces/<system>/<namespace>/`: namespace settings (service account, quota, labels).

Services live in the `gitops-services` repo.
