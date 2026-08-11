## if-else Syntax

{% raw %}
```gotemplate
{{ if PIPELINE }}
    # Do something
{{ else if OTHER_PIPELINE }}
    # Do something else
{{ else }}
    # Default case
{{ end }}
```
{% endraw %}

## Logic and Flow Control Functions

- [Logic and Flow Control Functions](https://helm.sh/docs/chart_template_guide/function_list/#logic-and-flow-control-functions)
- Helm includes numerous logic and control flow functions including `and`, `coalesce`, `default`, `empty`, `eq`, `fail`, `ge`, `gt`, `le`, `lt`, `ne`, `not`, and `or`.

---

## if-else eq

#### Examine the iechart1 chart from [github repo](iechart1/)

```bash
# Get the chart locally
cd $HOME
git clone https://github.com/lerndevops/helm-charts

cd $HOME/helm-charts/05-create-helm-charts/07-flow-control/iechart1
```

```bash
# Observe the values and templates
cat values.yaml
cat templates/deployment.yaml
```

```bash
# Dry run the chart and observe the rendered output

cd $HOME/helm-charts/05-create-helm-charts/07-flow-control/iechart1

helm install iec1-rel . --dry-run
```

```yaml
# Sample output

NAME: iec1-rel
LAST DEPLOYED: Tue Oct 10 20:14:17 2023
NAMESPACE: default
STATUS: pending-install
REVISION: 1
TEST SUITE: None

HOOKS:

MANIFEST:
---
# Source: iec1/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iec1-rel-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: iec
  template:
    metadata:
      labels:
        app: iec
    spec:
      containers:
        - name: sampleapp
          image: docker.io/lerndevops/samples:pyapp-v2
          ports:
            - containerPort: 8080
```

---

## if-else AND

#### Examine the iechart2 chart from [github repo](iechart2/)

```bash
# Get the chart locally
cd $HOME
git clone https://github.com/lerndevops/helm-charts

cd $HOME/helm-charts/05-create-helm-charts/07-flow-control/iechart2
```

```bash
# Observe the values and templates
cat values.yaml
cat templates/deployment.yaml
```

```bash
# Dry run the chart and observe the rendered output

cd $HOME/helm-charts/05-create-helm-charts/07-flow-control/iechart2

helm install iec2-rel . --dry-run
```

---

## if-else OR

#### Examine the iechart3 chart from [github repo](iechart3/)

```bash
# Get the chart locally
cd $HOME
git clone https://github.com/lerndevops/helm-charts

cd $HOME/helm-charts/05-create-helm-charts/07-flow-control/iechart3
```

```bash
# Observe the values and templates
cat values.yaml
cat templates/deployment.yaml
```

```bash
# Dry run the chart and observe the rendered output

cd $HOME/helm-charts/05-create-helm-charts/07-flow-control/iechart3

helm install iec3-rel . --dry-run
```

---

## if-else NOT

#### Examine the iechart4 chart from [github repo](iechart4/)

```bash
# Get the chart locally
cd $HOME
git clone https://github.com/lerndevops/helm-charts

cd $HOME/helm-charts/05-create-helm-charts/07-flow-control/iechart4
```

```bash
# Observe the values and templates
cat values.yaml
cat templates/deployment.yaml
```

```bash
# Dry run the chart and observe the rendered output

cd $HOME/helm-charts/05-create-helm-charts/07-flow-control/iechart4

helm install iec4-rel . --dry-run
```
