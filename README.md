# TP Kubernetes

Travaux pratiques Kubernetes réalisés en local avec Minikube.

## Environnement

- Minikube avec le driver Podman, runtime containerd
- `kubectl` via `minikube kubectl --`

```sh
minikube start --driver=podman --container-runtime=containerd
```

## TPs

| TP | Sujet |
|---|---|
| [TP1](tp1/README.md) | Découverte de Minikube : Pods, Deployments, Services |

Chaque dossier `tpN/` contient le rapport (`README.md`), les fichiers YAML et les captures d'écran (`screenshots/`).
