# Helm Templates: Built-In Objects

- **Objects are passed into a template from the template engine.**
- **Objects can be simple and have just one value, or they can contain other objects and functions.**
- **For example, the `Release` object contains several objects (such as `.Release.Name`) and the `Files` object provides multiple functions.**

## Helm Built-In Objects

- **Release**
- **Chart**
- **Values**
- **Capabilities**
- **Template**
- **Files**

## Create a Simple Chart and Clean Up NOTES.txt

```bash
# Create Helm Chart
helm create $HOME/antiks

# Remove all content from NOTES.txt
cd $HOME/antiks/templates
> NOTES.txt

cd $HOME

# Helm install --dry-run
helm install antiks antiks/ --dry-run
```

## Root (.) Object

```bash
# Update NOTES.txt
```

{% raw %}
```gotemplate
{{/* Root or Dot or Period Object */}}
Root Object: {{ . }}
```
{% endraw %}

```bash
cd $HOME

# Helm install with --dry-run
helm install antiks antiks/ --dry-run
```

### Sample Output

```text
NOTES:
Root Object: map[Capabilities:0xc00097c120 Chart:{{app1 [] 0.1 A Helm Chart for app1 [] [] v2 1.0 false map[] [] } true} Files:map[] Release:map[IsInstall:true IsUpgrade:false Name:app1 Namespace:default Revision:1 Service:Helm] Subcharts:map[] Template:map[BasePath:app1/templates Name:app1/templates/NOTES.txt] Values:map[]]
```

## Release Object

- This object describes the Helm release.
- It contains several fields related to the release lifecycle.

```bash
vi $HOME/antiks/templates/NOTES.txt
```

{% raw %}
```gotemplate
{{/* Release Object */}}
Release Name: {{ .Release.Name }}
Release Namespace: {{ .Release.Namespace }}
Release IsUpgrade: {{ .Release.IsUpgrade }}
Release IsInstall: {{ .Release.IsInstall }}
Release Revision: {{ .Release.Revision }}
Release Service: {{ .Release.Service }}
```
{% endraw %}

```bash
# Helm install with --dry-run
helm install antiks antiks/ --dry-run
```

### Sample Output

```text
NOTES:
Release Name: myapp101
Release Namespace: default
Release IsUpgrade: false
Release IsInstall: true
Release Revision: 1
Release Service: Helm
```

## Chart Object

- Any data in `Chart.yaml` can be accessed using the Chart object.
- Reference: https://helm.sh/docs/topics/charts/#the-chartyaml-file

```bash
vi $HOME/antiks/templates/NOTES.txt
```

{% raw %}
```gotemplate
{{/* Chart Object */}}
Chart Name: {{ .Chart.Name }}
Chart Version: {{ .Chart.Version }}
Chart AppVersion: {{ .Chart.AppVersion }}
Chart Type: {{ .Chart.Type }}
Chart Name and Version: {{ .Chart.Name }}-{{ .Chart.Version }}
```
{% endraw %}

```bash
cd $HOME

# Helm install with --dry-run
helm install antiks antiks/ --dry-run
```

### Sample Output

```text
Chart Name: antiks
Chart Version: 0.1.0
Chart AppVersion: 0.1.0
Chart Type: application
Chart Name and Version: antiks-0.1.0
```

## Values Object

- Values are passed into templates from `values.yaml` and user-supplied value files.

### Update values.yaml

```yaml
replicaCount: 2

image:
  repository: docker.io/lerndevops/samples
  tag: pyapp-v1

service:
  type: LoadBalancer
```

### Update NOTES.txt

{% raw %}
```gotemplate
{{/* Values Object */}}
Replica Count: {{ .Values.replicaCount }}
Image Repository: {{ .Values.image.repository }}
Service Type: {{ .Values.service.type }}
```
{% endraw %}

```bash
cd $HOME

# Helm install with --dry-run
helm install antiks antiks/ --dry-run
```

### Sample Output

```text
Replica Count: 2
Image Repository: docker.io/lerndevops/samples
Service Type: LoadBalancer
```

## Capabilities Object

- Provides information about Kubernetes and Helm capabilities.

```bash
vi $HOME/antiks/templates/NOTES.txt
```

{% raw %}
```gotemplate
{{/* Capabilities Object */}}
Kubernetes Cluster Version Major: {{ .Capabilities.KubeVersion.Major }}
Kubernetes Cluster Version Minor: {{ .Capabilities.KubeVersion.Minor }}
Kubernetes Cluster Version: {{ .Capabilities.KubeVersion }}
Kubernetes Cluster Version String: {{ .Capabilities.KubeVersion.Version }}
Helm Version: {{ .Capabilities.HelmVersion }}
Helm Version SemVer: {{ .Capabilities.HelmVersion.Version }}
```
{% endraw %}

```bash
cd $HOME

# Helm install with --dry-run
helm install antiks antiks/ --dry-run
```

### Sample Output

```text
Kubernetes Cluster Version Major: 1
Kubernetes Cluster Version Minor: 27
Kubernetes Cluster Version: v1.27.2
Kubernetes Cluster Version String: v1.27.2
Helm Version: {v3.12.1 f32a527a060157990e2aa86bf45010dfb3cc8b8d clean go1.20.5}
Helm Version SemVer: v3.12.1
```

## Template Object

- Contains information about the currently executing template.

```bash
vi $HOME/antiks/templates/NOTES.txt
```

{% raw %}
```gotemplate
{{/* Template Object */}}
Template Name: {{ .Template.Name }}
Template Base Path: {{ .Template.BasePath }}
```
{% endraw %}

```bash
cd $HOME

# Helm install with --dry-run
helm install antiks antiks/ --dry-run
```

### Sample Output

```text
Template Name: antiks/templates/NOTES.txt
Template Base Path: antiks/templates
```

## Files Object

- Provides access to files packaged inside a chart.
- Reference: https://helm.sh/docs/chart_template_guide/accessing_files/

### Create Sample Files

```bash
vi $HOME/antiks/app1.conf
```

```text
naresh: naresh
learning: helmcharts
```

```bash
mkdir -p $HOME/antiks/conf

vi $HOME/antiks/conf/app.props
```

```text
appName: antiks
type: webapp
stateless: true
```

### Update NOTES.txt

{% raw %}
```gotemplate
{{/* Files Object */}}
File Get: {{ .Files.Get "app1.conf" }}
File Glob as Config: {{ (.Files.Glob "conf/*").AsConfig }}
File Glob as Secret: {{ (.Files.Glob "conf/*").AsSecrets }}
File Lines: {{ .Files.Lines "app1.conf" }}
File Lines: {{ .Files.Lines "conf/app.props" }}
File Glob: {{ .Files.Glob "conf/*" }}
```
{% endraw %}

```bash
cd $HOME

# Helm install with --dry-run
helm install antiks antiks/ --dry-run
```

## Additional References

- https://helm.sh/docs/chart_template_guide/builtin_objects/
- https://helm.sh/docs/topics/charts/#the-chartyaml-file
