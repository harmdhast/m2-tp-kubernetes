# TP1 – Découverte et prise en main de Kubernetes avec Minikube

## Partie 1 – Démarrage de Minikube

### 1.1 Vérifier l'installation de Minikube

```sh
minikube version
kubectl version --client
```
![](<screenshots/Pasted image 20261201153213.png>)
### 1.2 Démarrer le cluster

```sh
minikube start
# Podman
minikube start --driver=podman --container-runtime=containerd
```
![](<screenshots/Pasted image 20261201153238.png>)
### 1.3 Vérifier l'état du cluster

```sh
minikube status
minikube kubectl cluster-info
```
![](<screenshots/Pasted image 20261201153340.png>)
### 1.4 Version de Kubernetes

```sh
minikube kubectl version | grep "Server Version"
```
![](<screenshots/Pasted image 20261201153455.png>)
## Partie 2 – Découverte de kubectl

### 2.1 Lister les nœuds

```sh
minikube kubectl get nodes
```
![](<screenshots/Pasted image 20261201153536.png>)
### 2.2 Informations détaillées du nœud principal

```sh
minikube kubectl describe node minikube
```
![](<screenshots/Pasted image 20261201153612.png>)
### 2.3 Lister les namespaces

```sh
minikube kubectl get namespaces
```
![](<screenshots/Pasted image 20261201153640.png>)
### 2.4 Namespace par défaut

```sh
minikube kubectl config get-contexts
```
![](<screenshots/Pasted image 20261201153704.png>)
Le namespace par défaut est : `default`
## Partie 3 – Création d'un Pod

### 3.1 Fichier YAML du Pod
Voir `pod.yaml`
### 3.2 Créer le Pod

```sh
minikube kubectl -- apply -f pod.yaml
```
![](<screenshots/Pasted image 20261201160927.png>)
### 3.3 Vérifier la création

```sh
minikube kubectl -- get pods
```
![](<screenshots/Pasted image 20261201160956.png>)
### 3.4 Observer l'état du Pod

```sh
minikube kubectl -- get pod nginx-pod -o wide
minikube kubectl -- describe pod nginx-pod
```
![](<screenshots/Pasted image 20261201161102.png>)
![](<screenshots/Pasted image 20261201161228.png>)
### 3.5 Logs du Pod

```sh
kubectl logs nginx-pod
```
![](<screenshots/Pasted image 20261201161305.png>)
## Partie 4 – Déploiement avec un Deployment

### 4.1 Fichier YAML du Deployment

Voir `deployment.yaml`
### 4.2 Appliquer le Deployment

```sh
minikube kubectl -- apply -f deployment.yaml
```
![](<screenshots/Pasted image 20261201161948.png>)
### 4.3 Vérifier le nombre de Pods

```sh
minikube kubectl -- get deployment nginx-deployment
minikube kubectl -- get pods -l app=nginx
```
![](<screenshots/Pasted image 20261201162025.png>)
![](<screenshots/Pasted image 20261201162101.png>)
### 4.4 Modifier le nombre de réplicas

```sh
minikube kubectl -- scale deployment nginx-deployment --replicas=5
```
ou changer dans le `deployment.yaml` et re-apply.
![](<screenshots/Pasted image 20261201162235.png>)
### 4.5 Vérifier le changement

```sh
minikube kubectl -- get deployment nginx-deployment
minikube kubectl -- get pods -l app=nginx
```
![](<screenshots/Pasted image 20261201162258.png>)
![](<screenshots/Pasted image 20261201162318.png>)
## Partie 5 – Exposition de l'application

### 5.1 Fichier YAML du Service
Voir `service.yaml`.

```sh
minikube kubectl -- apply -f service.yaml
```
![](<screenshots/Pasted image 20261201162521.png>)
### 5.2 Type de Service

```sh
minikube kubectl -- get service nginx-service -o jsonpath='{.spec.type}{"\n"}'
```
![](<screenshots/Pasted image 20261201164454.png>)
### 5.3 Vérifier le Service

```sh
minikube kubectl -- get services
minikube kubectl -- get endpoints nginx-service
```
![](<screenshots/Pasted image 20261201164620.png>)
### 5.4 Rendre l'application accessible depuis un navigateur

```sh
minikube service nginx-service --url
```
![](<screenshots/Pasted image 20261201164657.png>)
### 5.5 Tester l'accès

```sh
curl http://127.0.0.1:<port>
```
![](<screenshots/Pasted image 20261201164926.png>)
## Partie 6 – Observation et diagnostic

### 6.1 Lister toutes les ressources

```sh
minikube kubectl -- get all
```
![](<screenshots/Pasted image 20261201165053.png>)
### 6.2 Décrire un Pod

```sh
minikube kubectl -- get pods -l app=nginx
minikube kubectl -- describe pod <nom-du-pod>
```
![](<screenshots/Pasted image 20261201165303.png>)
![](<screenshots/Pasted image 20261201165235.png>)
### 6.3 Événements

```sh
minikube kubectl -- get events --sort-by=.metadata.creationTimestamp
minikube kubectl -- describe deployment nginx-deployment
```
![](<screenshots/Pasted image 20261201165457.png>)
![](<screenshots/Pasted image 20261201165532.png>)
### 6.4 Supprimer un Pod et observer

```sh
minikube kubectl -- delete pod nginx-deployment-685fc6cb66-8k9hm && minikube kubectl -- get pods -l app=nginx -w
```
![](<screenshots/Pasted image 20261201171208.png>)
## Partie 7 – Nettoyage

### 7.1 Supprimer le Deployment

```sh
minikube kubectl -- delete -f deployment.yaml
```
![](<screenshots/Pasted image 20261201172708.png>)
### 7.2 Supprimer le Service

```sh
minikube kubectl -- delete -f service.yaml
minikube kubectl -- delete -f pod.yaml
```
![](<screenshots/Pasted image 20261201172744.png>)
![](<screenshots/Pasted image 20261201172759.png>)
### 7.3 Vérifier qu'aucune ressource n'est active

```sh
minikube kubectl -- get all
```
![](<screenshots/Pasted image 20261201172823.png>)
### 7.4 Arrêter Minikube

```sh
minikube stop
```
![](<screenshots/Pasted image 20261201172859.png>)
## Questions de réflexion
### 1. Quel est lʼintérêt dʼutiliser un Deployment plutôt quʼun Pod seul ?
Un Deployment créé un ReplicaSet qui permet de recréer les pods en cas de panne et de scaler en fonction du besoin. Il permet aussi les mises à jour progressives avec rollback.
### 2. Quel est le rôle dʼun Service dans Kubernetes ?
Il fournit une adresse IP et un nom DNS stables. Il permet aussi de filtrer sur les labels et de repartir le traffic. Il permet de s'abstraire du networking fixe des pods.
### 3. En quoi Minikube est-il utile pour lʼapprentissage de Kubernetes ?
Minikube permet de deployer et utiliser un cluster kubernetes de test facilement .
### 4. Quels seraient les impacts dʼune panne dʼun Pod dans un Deployment ?
Le ReplicaSet va recréer le pod. Le service reste accessible grace au Service et garde le traffic sur les Pods sains.
