*This project has been created as part of 42 curriculum by lmilando and mzouhir*

# Description
Configuration repository of a local kubernetes (k3d) piloted by Argo CD.

This repo is the **source of truth**:  the state of the cluster must corresponds to its content.
It contains declaratives configurations (Helm Chart, Argo CD's Application ),not docker images.
The images are in Docker Hub: [`wil42/playground`](https://hub.docker.com/r/wil42/playground) (tags `v1` et `v2`).

## Structure
```text
lmilando-iot-conf/
├── README.md
├── argocd/
│   └── applications/
│       └── playground.yaml      # Argo CD's Application
└── charts/
    └── playground/
        ├── Chart.yaml           # Chart Metadata
        ├── values.yaml          # Values 
        └── templates/
            ├── _helpers.tpl     # Names and labels 
            ├── deployment.yaml  # Deployment playground
            └── service.yaml     # Service ClusterIP (port 8888)
```
1. Argo CD read this repo
1. then it generate manifests with Helm
1. It compares desired state with cluster state, every ~3 min
1. If it's different, then it synchronizes


# Instructions

## Config repo
Put all files in conf/ directory in a github repo
The choosen repo for our project is https://github.com/roxanmlr/lmilando-iot-conf

## Init
Launch all scripts in the scripts/ directory

## Bootstrap
```bash
sudo kubectl apply -n argocd -f argocd/applications/playground.yaml
```

## Check pods
```bash
 sudo kubectl -n playground get pods
 sudo kubectl -n playground exec -it deploy/playground -- sh
```
## Deploy a new version

Modify `charts/playground/values.yaml`
```yaml
image:
  tag: v2
```

then :
```bash
git add charts/playground/values.yaml
git commit -m "Deploy playground v2"
git push origin main
```

No commands `kubectl apply`, `helm upgrade` or `argocd app sync` are necessary.

## Rewinding
```bash
sudo kubectl -n argocd get application playground
sudo kubectl -n playground get deploy playground -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
sudo kubectl -n playground port-forward svc playground 8888:8888
curl http://localhost:8888/
```

## Cleaning
```bash
sudo k3d cluster delete dev-cluster
```
