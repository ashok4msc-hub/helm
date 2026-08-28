## Add Repo Info to local 

```console
helm repo add <REPO-NAME> <REPO-URL>

helm repo add nareshwart https://nareshwart.github.io/helm/
helm repo update

Note: REPO-NAME can be any value 
```

## search Charts available in a repo  
```console 

helm search repo <REPO-NAME>

ex: helm search repo nareshwart
```

## Install Chart

```console

$ helm install [RELEASE_NAME] nareshwart/springbootapp

ex: helm install springbootapp nareshwart/springbootapp

Note: RELEASE_NAME can be any value 
```

## Upgrade Chart

```console

$ helm upgrade [RELEASE_NAME] nareshwart/springbootapp

ex: helm upgrade springbootapp nareshwart/springbootapp
```

## Uninstall Chart

```console

$ helm uninstall [RELEASE_NAME]

ex: helm uninstall springbootapp
```

## Download Chart to local 
```console

helm search repo nareshwart

helm pull nareshwart/springbootapp --untar --untardir /tmp 
```

## to know different versions of perticular chart from repo 
```console
helm search repo nareshwart/springbootapp --versions 
```

## install specific version of chart from repo 
```console
helm install springboot-v1 nareshwart/springbootapp --version 0.1
helm install springboot-v2 nareshwart/springbootapp --version 0.2
```  