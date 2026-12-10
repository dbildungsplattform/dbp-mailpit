# Repository guide

This repository develops a Helm chart for deploying Mailpit on Kubernetes.
It also contains an Ansible role that deploys the chart.

## Structure

- `charts/mailpit/Chart.yaml` defines the application chart and its versions;
  `values.yaml` contains its default configuration.
- `charts/mailpit/templates/` contains the Kubernetes resource templates and
  shared Helm helpers.
- `ansible/roles/mailpit/` contains the deployment role: `defaults/` defines
  role variables, `tasks/` validates inputs and installs the chart, and
  `templates/values.yaml` maps role variables to chart values.
- `collections/requirements.yml` lists the Ansible collection used by CI.
- `.github/workflows/` contains linting, validation, scanning, and publishing
  workflows. `helm_lint2sarif.py` and `kubeconform2sarif.py` convert validation
  output to SARIF for those workflows.
- `.releaserc` configures semantic-release; `renovate.json` configures
  dependency updates.

## Working on the chart

- Keep chart defaults, templates, and any affected Ansible role variables and
  values mapping consistent. Check both direct Helm and Ansible deployments
  when changing their shared configuration.
- Run `helm lint charts/mailpit` and render changes with
  `helm template charts/mailpit`. CI also validates rendered resources with
  kubeconform, runs ansible-lint, and scans configuration with Trivy.
- Chart metadata is in `Chart.yaml`. CI packages development charts on pushes
  outside `release`; the `release` branch uses semantic-release and publishes
  the chart to GHCR.
