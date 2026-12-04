# TP2 – Partie 1 : Pods, Deployments, Services, Volumes et Scheduling

Sujet : [`sujet.pdf`](sujet.pdf).

Règles : manifests déclaratifs, un fichier par exercice dans [`manifests/`](manifests/) (commandes lancées depuis ce dossier), pas de tag `latest` (`nginx:1.27`, `busybox:1.36`, `traefik/whoami:v1.10`).

Les noeuds du profil `tp2` s'appellent `tp2` et `tp2-m02`.

Sur les noeuds Minikube, les règles kube-proxy sont dans le backend nftables : utiliser `iptables-nft` et `iptables-nft-save` (`iptables` pointe sur le backend legacy, sans table `nat`).

## Partie 0 – Préparation du cluster

### 0.1 Cluster multi-noeuds

```sh
# Cluster avec podman
minikube start -p tp2 --nodes 2 --driver=podman --container-runtime=containerd
# Alias kubectl
alias kubectl="minikube -p tp2 kubectl --"
```

```sh
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl get daemonsets -n kube-system
```

![Noeuds et podCIDR](screenshots/p0-01.png)

![Pods de kube-system](screenshots/p0-02.png)

**Associez chaque Pod de `kube-system` à un composant vu en cours.**

| Pod | Composant | Rôle |
|---|---|---|
| `etcd-tp2` | etcd | Base clé-valeur qui stocke l'état du cluster |
| `kube-apiserver-tp2` | API Server | Point d'entrée unique, valide et persiste les objets dans etcd |
| `kube-controller-manager-tp2` | Controller Manager | Boucles de contrôle (ReplicaSet, Deployment, Node, EndpointSlice…) |
| `kube-scheduler-tp2` | Scheduler | Choisit le noeud de chaque Pod non assigné |
| `kube-proxy-*` | kube-proxy | Programme les règles iptables des Services sur chaque noeud |
| `kindnet-*` | Plugin CNI | Réseau des Pods : IP, routes inter-noeuds |
| `coredns-*` | DNS du cluster | Résout les noms de Services (Service `kube-dns`) |
| `storage-provisioner` | Addon Minikube | Crée les PV de la StorageClass `standard` |

**Quel Pod de `kube-system` correspond au plugin réseau (CNI) ? Pourquoi tourne-t-il sur chaque noeud, comme `kube-proxy` ?**

`kindnet`. Il est déployé en DaemonSet, comme `kube-proxy`. Chaque noeud doit configurer localement le réseau de ses Pods : interfaces veth, IP prise dans le podCIDR du noeud, routes vers les podCIDR des autres noeuds. kube-proxy doit aussi écrire les règles iptables dans le noyau de chaque noeud.

**Le kubelet apparaît-il comme un Pod ? Vérifiez-le directement sur un noeud.**

Non. Le kubelet est un service systemd sur chaque noeud. C'est lui qui démarre les Pods, static Pods compris, via le runtime containerd.

### 0.2 Namespace de travail

```sh
kubectl create namespace tp2
kubectl config set-context --current --namespace=tp2
kubectl config view --minify | grep namespace
```

![Contexte et namespace](screenshots/p0-03.png)

**Où est stockée cette information ?**

Dans le fichier kubeconfig côté client (`~/.kube/config`), champ `namespace` du contexte `tp2`.

## Partie 1 – Impératif vs Déclaratif

### 1.1 Générer un manifest

```sh
kubectl run web --image=nginx:1.27 --dry-run=client -o yaml > 01-pod-web.yaml
kubectl create deployment web-deploy --image=nginx:1.27 --replicas=3 --dry-run=client -o yaml > 01-deploy-web.yaml
```

### 1.2 Impératif vs déclaratif sur un même fichier

```sh
# 1. Impératif
kubectl create -f 01-pod-web.yaml
kubectl create -f 01-pod-web.yaml

# 2. Déclaratif
kubectl delete -f 01-pod-web.yaml
kubectl apply -f 01-pod-web.yaml
kubectl apply -f 01-pod-web.yaml

# 3. Ajout du label version: "1.31" dans 01-pod-web.yaml
kubectl apply -f 01-pod-web.yaml
kubectl get pod web --show-labels
```

![create vs apply](screenshots/p1-01.png)

*Le `configured` vient d'un changement d'image (nginx), d'où le redémarrage du container.*

**Quelle est la différence de comportement entre les deux approches ?**

`create` donne l'ordre de créer. Le second appel échoue avec `AlreadyExists`. `apply` décrit un état désiré : premier appel `created`, deuxième `unchanged`, après ajout du label `configured`. `apply` compare le fichier à l'objet existant et ne patche que la différence. Il est idempotent.

**Pourquoi l'approche déclarative est-elle recommandée en production ?**

Le fichier est la source de vérité. Le même fichier rejoué donne le même résultat sur n'importe quel cluster. Il permet aussi l'automatisation (CI/CD).

**Quel est l'intérêt de versionner ces fichiers dans Git ?**

Historique et audit de chaque changement. Revue avant déploiement avec MR. Reconstruction d'un cluster complet après incident. Utilisation de CI/CD intégrée à git.

## Partie 2 – Pods avancés

### 2.1 Pod multi-containers et namespace réseau partagé

Voir [`02-web-sidecar.yaml`](manifests/02-web-sidecar.yaml) (containers `web` et `writer`, volume `emptyDir` partagé).

```sh
kubectl apply -f 02-web-sidecar.yaml
kubectl exec -it web-sidecar -c writer -- sh
```

Dans le shell `writer` :

```sh
ip addr
netstat -tln
wget -qO- http://localhost
sleep 5; wget -qO- http://localhost
```

```sh
kubectl logs web-sidecar -c web
kubectl logs web-sidecar -c writer
kubectl get pod web-sidecar -o wide
```

**Pourquoi voit-on le port 80 en écoute depuis `writer`, alors que nginx tourne dans un autre container ?**

Les containers d'un Pod partagent le même namespace réseau. Ils ont les mêmes interfaces, la même table de sockets et le même `localhost`.

**Combien d'adresses IP possède ce Pod ? Comparez avec l'IP indiquée par Kubernetes.**

Une seule IP routable, sur `eth0`, plus `127.0.0.1` sur `lo`. L'IP appartient au Pod, pas au container.

**Que se passe-t-il si deux containers d'un même Pod veulent écouter sur le même port ?**

Le second `bind()` échoue avec `address already in use`. Les containers d'un Pod doivent se répartir les ports.

**Que se passe-t-il si vous voulez 5 nginx mais 1 seul writer ? Qu'en déduisez-vous sur la « règle d'or » vue en cours ?**

C'est impossible dans ce Pod : l'unité de scaling est le Pod entier. 5 replicas donnent 5 nginx et 5 writers. Règle d'or : un Pod = une instance d'une application.

![Shell dans writer](screenshots/p2-01.png)

![Logs de web](screenshots/p2-02.png)

![Logs de writer](screenshots/p2-03.png)

![IP du Pod web-sidecar](screenshots/p2-04.png)

### 2.2 Init container

Voir [`02-web-init.yaml`](manifests/02-web-init.yaml).

```sh
# Terminal 2
kubectl get pods -l app=web-init -w

kubectl apply -f 02-web-init.yaml
kubectl exec web-init -- curl -s localhost

# Rendre l'init container en échec (ligne commentée dans 02-web-init.yaml)
kubectl delete -f 02-web-init.yaml
kubectl apply -f 02-web-init.yaml
kubectl describe pod web-init
kubectl logs web-init -c init
```

![Init container réussi](screenshots/p2-05.png)

*Terminal 2 (haut) : `Init:0/1` → `PodInitializing` → `Running`. Le premier `exec` est lancé avant le démarrage de `web`.*

![Init container en échec](screenshots/p2-06.png)

*Init container en échec : `Init:Error` puis `Init:CrashLoopBackOff`.*

![describe web-init](screenshots/p2-07.png)

*L'init container sort en code 1, `web` reste `Waiting` (`PodInitializing`).*

![Logs de l'init container](screenshots/p2-08.png)

**Quels statuts successifs avez-vous observés dans les deux cas ?**

Succès : `Pending` → `Init:0/1` → `PodInitializing` → `Running`

Échec : `Pending` → `Init:0/1` → `Init:Error` → `Init:0/1` (relance) → `Init:Error` → `Init:CrashLoopBackOff` → Répète

**Le container nginx a-t-il démarré lorsque l'init container échoue ?**

Non. `describe` montre `web` en `Waiting`, raison `PodInitializing`, 0 redémarrage. Un container principal ne démarre qu'après la réussite de tous les init containers.

**Citez deux cas d'usage d'un init container en contexte infra.**

- Attendre une dépendance (base de données, DNS) avant de démarrer l'application.
- Préparer un volume : générer la configuration, récupérer des certificats, corriger les permissions.

## Partie 3 – Labels, sélecteurs et ReplicaSet

### 3.1 Jouer avec les labels

```sh
kubectl run pod-a --image=nginx:1.27 --labels=app=portal,env=dev,tier=frontend
kubectl run pod-b --image=nginx:1.27 --labels=app=portal,env=prod,tier=frontend
kubectl run pod-c --image=nginx:1.27 --labels=app=portal,env=prod,tier=backend
kubectl run pod-d --image=nginx:1.27 --labels=app=monitoring,env=qa,tier=frontend
```

```sh
# 1. portal en prod
kubectl get pods -l app=portal,env=prod
# 2. env dev ou qa
kubectl get pods -l 'env in (dev,qa)'
# 3. pas frontend (tier présent et différent de frontend)
kubectl get pods -l 'tier,tier!=frontend'
kubectl get pods -l 'tier,tier notin (frontend)'
# 4. une colonne par label
kubectl get pods -L app,env,tier

kubectl label pod pod-a env=prod --overwrite
kubectl get pods -L app,env,tier
```

**Lesquelles de vos requêtes sont *equality-based* et lesquelles sont *set-based* ?**

- Equality-based : `app=portal,env=prod` (1) et `tier!=frontend` (3).
- Set-based : `env in (dev,qa)` (2), `tier notin (frontend)` (3) et `tier` seul (existence du label).
- `-L` (4) n'est pas un sélecteur : il ajoute seulement des colonnes.

`!=` et `notin` retiennent aussi les Pods sans label `tier` (ici `web`, `web-sidecar`). D'où le `tier,` en tête du sélecteur 3.

**Pourquoi faut-il une option particulière pour modifier un label existant ?**

Sans option, `kubectl` refuse : `error: 'env' already has a value (dev), and --overwrite is false`. Les labels pilotent les sélecteurs des Services et contrôleurs : `--overwrite` évite d'écraser une valeur par erreur.

![Sélecteurs](screenshots/p3-01.png)

![Label écrasé](screenshots/p3-02.png)

```sh
kubectl delete pods -l 'app in (portal,monitoring)'
```

### 3.2 ReplicaSet et self-healing

Voir [`03-portal-rs.yaml`](manifests/03-portal-rs.yaml).

```sh
kubectl apply -f 03-portal-rs.yaml
kubectl get rs portal-rs
kubectl get pods -l app=portal-rs --show-labels

# 1. Supprimer un Pod
kubectl delete pod <pod-portal-rs>
kubectl get pods -l app=portal-rs

# 2. Pod isolé avec le même label
kubectl run intrus --image=nginx:1.27 --labels=app=portal-rs
kubectl get pods -l app=portal-rs

# 3. Retirer le label app d'un Pod
kubectl label pod <pod-portal-rs> app-
kubectl get pods --show-labels
kubectl describe rs portal-rs
```

![Pod supprimé et remplacé](screenshots/p3-03.png)

*Terminal 2 : le Pod supprimé est remplacé immédiatement.*

![Pod intrus supprimé](screenshots/p3-04.png)

*Terminal 2 : le Pod `intrus` est adopté puis supprimé.*

![Label retiré](screenshots/p3-05.png)

![Pod orphelin](screenshots/p3-06.png)

*`ownerReferences` vide : le Pod n'appartient plus au ReplicaSet.*

**Expliquez chaque comportement observé en vous appuyant sur la notion de boucle de contrôle (Controller Manager).**

Le contrôleur ReplicaSet compte en boucle les Pods qui correspondent à `app=portal-rs`, compare à 3 et corrige l'écart.

1. Pod supprimé : 2/3, un remplaçant est créé en moins d'une seconde.
2. `intrus` : 4/3, le ReplicaSet l'adopte puis supprime l'excédent. Il choisit le Pod pas encore prêt : l'intrus (event `Deleted pod: intrus`).
3. Label retiré : 2/3, un nouveau Pod est créé. Le Pod modifié n'est pas supprimé.

**Que devient le Pod dont vous avez retiré le label ? En quoi est-ce utile pour analyser un Pod défaillant sans impacter la production ?**

Il reste `Running` mais devient orphelin : `ownerReferences` vide, plus ciblé par les Services. On peut l'analyser (`exec`, `logs`) hors trafic pendant que le ReplicaSet le remplace. Il faut le supprimer à la main ensuite.

**Pourquoi ne crée-t-on presque jamais de ReplicaSet directement ?**

Un ReplicaSet ne met pas à jour les Pods existants quand son template change. Le Deployment pilote les ReplicaSets et ajoute rolling update, historique et rollback.

```sh
kubectl delete -f 03-portal-rs.yaml
kubectl delete pod <pod-sans-label>
kubectl get pods
```

## Partie 4 – Deployments, Rolling Update et Rollback

### 4.1 Deployment de l'API

Voir [`04-api-deploy.yaml`](manifests/04-api-deploy.yaml) (4 replicas, `app: api`, `tier: backend`, requests/limits, readinessProbe HTTP 80, `maxSurge: 1`, `maxUnavailable: 0`).

```sh
kubectl apply -f 04-api-deploy.yaml
kubectl get deploy,rs,pods -l app=api
kubectl annotate deployment api kubernetes.io/change-cause="initial: whoami v1.10"
```

Noms générés : Deployment `api` → ReplicaSet `api-f577dbf86` (hash du template, aussi en label `pod-template-hash`) → Pods `api-f577dbf86-h7rgb` (suffixe aléatoire). Les Pods sont répartis sur les deux noeuds.

![Deployment api](screenshots/p4-01.png)

![Pods api par noeud](screenshots/p4-02.png)

**Que signifient `maxSurge: 1` et `maxUnavailable: 0` concrètement pour 4 replicas ?**

Au plus 5 Pods (4 + 1), jamais moins de 4 Pods Ready. Les Pods sont remplacés un par un, sans perte de capacité.

**Pourquoi est-il dangereux, pour les autres applications du noeud, de ne pas définir de limits ?**

Un container sans limit peut consommer tout le CPU et la RAM du noeud et impacter les autres applications.

### 4.2 Rolling update

```sh
# Terminal 2
kubectl get pods -l app=api -w

# Modifier l'image en traefik/whoami:v1.11 dans 04-api-deploy.yaml
kubectl apply -f 04-api-deploy.yaml
kubectl annotate deployment api kubernetes.io/change-cause="update: whoami v1.11"
kubectl rollout status deployment api
kubectl get rs -l app=api
kubectl rollout history deployment api
```

**Combien de ReplicaSets existent après la mise à jour ? Pourquoi l'ancien est-il conservé ?**

Deux : le nouveau à 4, l'ancien à 0. L'ancien sert au rollback : il suffit de le remonter. `revisionHistoryLimit` (10 par défaut) fixe le nombre conservé.

**Décrivez l'ordre dans lequel les Pods ont été créés et supprimés.**

1. Un Pod v1.11 est créé : `Pending` → `ContainerCreating` → `Running 0/1` → `1/1`.
2. Dès qu'il est Ready, un Pod v1.10 passe `Terminating` et le Pod v1.11 suivant est créé en même temps.
3. Le cycle se répète 4 fois, environ 35 s au total.

![Rolling update v1.11](screenshots/p4-03.png)

### 4.3 Mise à jour ratée et rollback

```sh
# Modifier l'image en traefik/whoami:v9.99 dans 04-api-deploy.yaml
kubectl apply -f 04-api-deploy.yaml
kubectl annotate deployment api kubernetes.io/change-cause="update: whoami v9.99 (KO)"

# 1. État des Pods et erreur
kubectl get pods -l app=api
kubectl describe pod <pod-api-en-erreur>
# 2. Disponibilité
kubectl get deployment api
# 3. Historique
kubectl rollout history deployment api
# 4. Rollback
kubectl rollout undo deployment api
kubectl rollout status deployment api
kubectl rollout history deployment api
```

`rollout undo` ne met pas à jour l'annotation `last-applied-configuration` (warning affiché) : le fichier doit être réaligné sur l'image active.

Observations :

1. Un seul Pod v9.99 est créé, en `ErrImagePull` puis `ImagePullBackOff` : `Failed to pull image "traefik/whoami:v9.99": ... NotFound`.
2. Toujours disponible : `READY 4/4`, `UP-TO-DATE 1`. Les 4 Pods v1.11 tournent, le rollout est bloqué.
3. `rollout history` : révisions 1, 2, 3 avec leur `CHANGE-CAUSE`.
4. `rollout undo` : le Pod v9.99 est supprimé, image revenue à v1.11. La révision 2 devient la révision 4 (historique `1, 3, 4`).

![Mise à jour v9.99](screenshots/p4-04.png)

![Erreur de pull](screenshots/p4-05.png)

![Historique avant rollback](screenshots/p4-06.png)

![Rollback](screenshots/p4-07.png)

**Pourquoi `maxUnavailable: 0` a-t-il protégé la production ici ?**

Aucun ancien Pod n'est supprimé avant qu'un nouveau soit Ready. Le Pod v9.99 ne l'est jamais : les 4 Pods en place restent intacts.

**Quelle aurait été la conséquence avec la stratégie `Recreate` ? Dans quel cas réel `Recreate` reste-t-elle pertinente ?**

Recreate supprime tous les Pods avant de créer les nouveaux : coupure totale jusqu'au rollback.

Pertinente quand deux versions ne peuvent pas coexister : migration de schéma incompatible, volume `ReadWriteOnce`, application à instance unique.

### 4.4 Recreate vs RollingUpdate

Voir [`04-api-recreate.yaml`](manifests/04-api-recreate.yaml) (copie de `api`, nom `api-recreate`, label `app: api-recreate`, `strategy.type: Recreate`).

```sh
kubectl apply -f 04-api-recreate.yaml
# Terminal 2
kubectl get pods -l app=api-recreate -w

# Modifier l'image dans 04-api-recreate.yaml
kubectl apply -f 04-api-recreate.yaml
kubectl delete -f 04-api-recreate.yaml
```

**Comparaison avec 4.2**

- Recreate : les 4 Pods passent `Terminating` ensemble, puis les 4 nouveaux sont créés ensemble. Environ 7 s sans aucun Pod Ready : coupure.
- RollingUpdate (4.2) : remplacement un par un, toujours 4 Pods Ready.

![Watch Recreate](screenshots/p4-08.png)

*Terminal 2 : les 4 Pods sont arrêtés ensemble avant la création des nouveaux.*

![Rollout Recreate](screenshots/p4-09.png)

## Partie 5 – Services et réseau

Base : Deployment `api` (4 replicas, [`04-api-deploy.yaml`](manifests/04-api-deploy.yaml)) et un Pod de test busybox :

```sh
kubectl run test --image=busybox:1.36 --restart=Never -- sleep 3600
```

`kubectl get endpoints` est déprécié depuis 1.33 et tronque la liste (`+ 3 more`) : utiliser les EndpointSlices ou `describe svc`.

### 5.1 Service ClusterIP et load balancing

Voir [`05-api-svc.yaml`](manifests/05-api-svc.yaml).

```sh
kubectl apply -f 05-api-svc.yaml
# 1. Endpoints vs IP des Pods
kubectl describe svc api | grep -E 'IP:|Endpoints'
kubectl get pods -l app=api -o wide
# 2. 10 appels
kubectl exec test -- sh -c 'for i in $(seq 1 10); do wget -qO- http://api | grep Hostname; done'
# 3. Scale à 6 (terminal 2 : kubectl get endpointslices -l kubernetes.io/service-name=api -w)
kubectl scale deployment api --replicas=6
kubectl describe svc api | grep Endpoints
```

**Le load balancing est-il effectif ? Quel composant le met en place sur chaque noeud ?**

Oui : les 10 appels touchent les 4 Pods, au hasard (pas de round-robin, un même Pod peut répondre plusieurs fois de suite). kube-proxy le met en place via les règles iptables de chaque noeud (5.3).

**Pourquoi l'IP du Service ne change-t-elle pas alors que celles des Pods changent ?**

La ClusterIP est virtuelle, allouée une fois à la création du Service. Seule la liste des endpoints suit les Pods (sélecteur + readiness).

![ClusterIP et load balancing](screenshots/p5-01.png)

![Scale à 6](screenshots/p5-02.png)

### 5.2 Résolution DNS dans le cluster

```sh
kubectl exec test -- cat /etc/resolv.conf
kubectl exec test -- nslookup api.tp2.svc.cluster.local
kubectl exec test -- wget -qO- http://api | grep Hostname
kubectl get svc -n kube-system kube-dns
```

`nslookup api` (nom court) résout bien mais busybox affiche aussi un `NXDOMAIN` par domaine de recherche et sort en code 1.

**Quel est le FQDN complet du Service `api` ?**

`api.tp2.svc.cluster.local` → `10.102.155.243` (ClusterIP).

**À quoi servent les domaines de recherche configurés dans le Pod ? Expliquez pourquoi le nom court `api` suffit.**

`search tp2.svc.cluster.local svc.cluster.local cluster.local` (+ `dns.podman`, hérité du noeud) et `ndots:5` : un nom court est complété avec chaque suffixe. `api` devient `api.tp2.svc.cluster.local`, car le Pod est dans le namespace `tp2`.

**Que se passe-t-il pour la résolution si le Pod DNS du cluster tombe ?**

`nameserver 10.96.0.10` est le Service `kube-dns` (Pods `coredns`). S'il tombe, les appels par nom échouent ; les appels par IP fonctionnent encore. Un seul replica `coredns` ici : point de défaillance unique.

![DNS](screenshots/p5-03.png)

### 5.3 Sous le capot : kube-proxy et iptables

```sh
kubectl get svc api
kubectl get pods -l app=api -o wide
kubectl exec test -- ping -c 2 -W 2 <ClusterIP-api>
kubectl exec test -- ping -c 2 -W 2 <IP-pod-api>
kubectl exec test -- wget -qO- http://<ClusterIP-api>

minikube -p tp2 ssh -- "sudo iptables-nft -t nat -L KUBE-SERVICES -n | grep tp2/api"
minikube -p tp2 ssh -- "sudo iptables-nft -t nat -L KUBE-SVC-<hash> -n"
minikube -p tp2 ssh -- "sudo iptables-nft -t nat -L KUBE-SEP-<hash> -n"
minikube -p tp2 ssh -- "ip addr | grep <ClusterIP-api>"

kubectl scale deployment api --replicas=2
minikube -p tp2 ssh -- "sudo iptables-nft -t nat -L KUBE-SVC-<hash> -n"
```

Chaînes : `KUBE-SERVICES` (ClusterIP `tcp dpt:80`) → `KUBE-SVC-<hash>` (choix du Pod) → `KUBE-SEP-<hash>` (un par Pod, `DNAT to:PodIP:80`).

**Pourquoi le ping vers l'IP du Service échoue-t-il alors que l'appel HTTP fonctionne ? L'IP du Service est-elle portée par une interface ?**

Aucune interface ne porte la ClusterIP (`ip addr` : rien). Elle n'existe que dans les règles NAT, qui ne matchent que TCP/80 : l'ICMP n'est pas traduit, 100 % de perte. Le ping vers l'IP d'un Pod répond.

**Comment iptables répartit-il le trafic entre les Pods ? Que deviennent ces règles si vous scalez à 2 replicas ?**

Module `statistic mode random` : avec 6 Pods, probabilités `0.1667`, `0.2`, `0.25`, `0.333`, `0.5`, puis la dernière règle sans condition. Chaque Pod a 1/6. À 2 replicas, kube-proxy réécrit la chaîne : une règle à `0.5` et une sans condition.

**Quel type de NAT est appliqué pour atteindre un Pod ?**

DNAT : `ClusterIP:80` → `PodIP:80`, inversé par conntrack au retour. `KUBE-MARK-MASQ` (SNAT) seulement pour une source hors `10.244.0.0/16` ou un Pod qui s'appelle lui-même.

![Ping ClusterIP vs Pod](screenshots/p5-04.png)

![Règles NAT du Service api](screenshots/p5-05.png)

*Chaînes NAT du Service `api` : `KUBE-SERVICES` → `KUBE-SVC` → `KUBE-SEP` (DNAT).*

![Chaîne KUBE-SVC à 2 replicas](screenshots/p5-06.png)

*Après le scale à 2 : une règle à `0.5` et une sans condition.*

### 5.4 Casser le sélecteur

```sh
# spec.selector app: apii dans 05-api-svc.yaml
kubectl apply -f 05-api-svc.yaml
kubectl get endpointslices -l kubernetes.io/service-name=api
kubectl describe svc api | grep -E 'Selector|Endpoints'
minikube -p tp2 ssh -- "sudo iptables-nft-save | grep tp2/api"
kubectl exec test -- wget -qO- -T 3 http://api
# remettre app: api
kubectl apply -f 05-api-svc.yaml
kubectl get endpointslices -l kubernetes.io/service-name=api
```

Observé : endpoints vides, chaînes `KUBE-SVC`/`KUBE-SEP` supprimées, règle `REJECT` `"tp2/api has no endpoints"`, `wget: ... Connection refused`.

**Quelle est la première chose à vérifier quand un Service « ne répond pas » ?**

Ses endpoints. Vides : le sélecteur ne correspond à aucun Pod Ready (comparer `describe svc` et `get pods --show-labels`).

![Sélecteur cassé](screenshots/p5-07.png)

![Sélecteur réparé](screenshots/p5-08.png)

### 5.5 Portail exposé en NodePort

Voir [`05-portal.yaml`](manifests/05-portal.yaml) (Deployment `portal` 2 replicas + Service NodePort `30080`).

Avec podman rootless, le réseau des noeuds (`192.168.58.0/24`) n'est pas joignable depuis la machine : on teste les IP des noeuds depuis un noeud, et le navigateur passe par `minikube service`.

```sh
kubectl apply -f 05-portal.yaml
kubectl get pods -l app=portal -o wide
kubectl get svc portal
kubectl get nodes -o wide
minikube -p tp2 ssh -- "curl -s http://192.168.58.2:30080 | grep title"
minikube -p tp2 ssh -- "curl -s http://192.168.58.3:30080 | grep title"
minikube -p tp2 service portal -n tp2 --url

minikube -p tp2 ssh -- "sudo iptables-nft -t nat -L KUBE-NODEPORTS -n"
minikube -p tp2 ssh -- "sudo iptables-nft-save -t nat | grep tp2/portal"

# nodePort: 25000 dans 05-portal.yaml
kubectl apply -f 05-portal.yaml
```

**Pourquoi le NodePort est-il accessible depuis les deux noeuds même si un Pod n'y tourne pas ?**

kube-proxy pose `KUBE-NODEPORTS` (`tcp dpt:30080`) sur chaque noeud, qui DNAT vers n'importe quel Pod du Service, y compris sur l'autre noeud. Vérifié avec 1 seul replica sur `tp2` : `192.168.58.3:30080` répond `200`.

**Pourquoi le NodePort est-il déconseillé en production ? Quelle alternative le cours propose-t-il ?**

Port haut ouvert sur tous les noeuds, IP des noeuds à connaître, pas de bascule si le noeud visé tombe, pas de TLS ni de routage par nom. Alternative : Service `LoadBalancer` ou Ingress.

**Que se passe-t-il si vous essayez le `nodePort: 25000` ?**

Refusé par l'API Server : `spec.ports[0].nodePort: Invalid value: 25000: provided port is not in the valid range. The range of valid ports is 30000-32767`.

![NodePort](screenshots/p5-09.png)

![Tunnel minikube service](screenshots/p5-10.png)

*Haut : tunnel `minikube service`. Bas : appel via ce tunnel.*

![nodePort 25000 refusé](screenshots/p5-11.png)

### 5.6 Port-forward

```sh
kubectl port-forward svc/api 8080:80
# autre terminal
for i in 1 2 3; do curl -s http://localhost:8080 | grep Hostname; done

kubectl port-forward pod/<pod-api> 8080:80
curl -s http://localhost:8080 | grep Hostname
```

**Dans quels cas le port-forward est-il utile, et pourquoi ne pas l'utiliser pour exposer une application ?**

Utile pour du debug ou un accès admin ponctuel (un Pod précis, une base interne). À ne pas utiliser pour exposer : tunnel local via l'API Server, actif tant que la commande tourne, et un seul Pod même via `svc/` (3 appels, 3 fois le même `Hostname`).

![Port-forward](screenshots/p5-12.png)

*Haut : port-forward actif. Bas : 3 appels, toujours le même Pod.*

## Partie 6 – Namespaces

### 6.1 Environnements dev et prod

Voir [`06-api.yaml`](manifests/06-api.yaml) (Deployment `api` 2 replicas + Service `api`, sans champ `namespace`).

```sh
kubectl create namespace dev
kubectl create namespace prod
kubectl apply -f 06-api.yaml -n dev
kubectl apply -f 06-api.yaml -n prod
kubectl get deploy,svc -n dev
kubectl get deploy,svc -n prod
```

**Pourquoi peut-on avoir deux objets portant le même nom ?**

Le nom n'est unique qu'à l'intérieur d'un namespace. `dev/api` et `prod/api` sont deux objets distincts, avec deux ClusterIP différentes.

**Quel champ du manifest aurait empêché ce déploiement multi-namespaces ?**

`metadata.namespace`. Avec `namespace: dev` dans le fichier, `apply -n prod` est refusé : `the namespace from the provided object "dev" does not match the namespace "prod"`.

![Même manifest dans dev et prod](screenshots/p6-01.png)

### 6.2 Communication inter-namespaces

```sh
kubectl get pods -n dev -o wide
kubectl get pods -n prod -o wide
kubectl run test -n dev --image=busybox:1.36 --restart=Never -- sleep 3600
kubectl exec -n dev test -- sh -c 'wget -qO- http://api | grep -E "Hostname|IP: 10"'
kubectl exec -n dev test -- sh -c 'wget -qO- http://api.prod | grep -E "Hostname|IP: 10"'
kubectl exec -n dev test -- sh -c 'wget -qO- http://api.prod.svc.cluster.local | grep Hostname'
```

Observé : `api` répond depuis un Pod de `dev`, `api.prod` depuis un Pod de `prod`.

**Quelle forme de nom DNS faut-il utiliser pour joindre un Service d'un autre namespace ?**

`<service>.<namespace>` (`api.prod`) ou le FQDN `api.prod.svc.cluster.local`.

**Les namespaces isolent-ils le réseau par défaut ? Un Pod de `dev` peut-il joindre les services de `prod` ? Quel objet permettra de filtrer ce trafic ?**

Non : le réseau des Pods est plat, `dev` joint `prod` sans restriction. Le filtrage se fait avec une `NetworkPolicy`, appliquée par le CNI.

![Appel inter-namespaces](screenshots/p6-02.png)

![Aucune NetworkPolicy](screenshots/p6-03.png)

### 6.3 Suppression en cascade

```sh
kubectl get all -n dev
kubectl delete namespace dev
kubectl get all -n dev
kubectl get namespaces
```

**Qu'est-il advenu des Deployments, Pods et Services ? Quel risque opérationnel cela représente-t-il ?**

Tout a été supprimé : Deployment, ReplicaSet, Pods (y compris `test`), Service, EndpointSlice, ConfigMap, ServiceAccount. Une seule commande, sans confirmation, efface un environnement entier. Parades : RBAC sur la suppression de namespaces, manifests dans Git, sauvegardes, PV en `Retain`.

![Suppression du namespace dev](screenshots/p6-04.png)

## Partie 7 – Volumes et persistance

### 7.1 emptyDir : éphémère

```sh
kubectl apply -f 02-web-sidecar.yaml
kubectl exec web-sidecar -c writer -- sh -c 'echo persist > /usr/share/nginx/html/test.txt'
kubectl exec web-sidecar -c web -- cat /usr/share/nginx/html/test.txt
kubectl delete -f 02-web-sidecar.yaml
kubectl apply -f 02-web-sidecar.yaml
kubectl exec web-sidecar -c web -- cat /usr/share/nginx/html/test.txt
```

**Le fichier a-t-il survécu ? Quelle est la durée de vie d'un emptyDir ?**

Non : `No such file or directory`. L'emptyDir vit autant que le Pod : il survit à un redémarrage de container (vérifié : `RESTARTS 1`, fichier présent) mais est supprimé avec le Pod.

![emptyDir perdu](screenshots/p7-01.png)

### 7.2 hostPath : lié au noeud

Voir [`07-writer-host.yaml`](manifests/07-writer-host.yaml) (`hostPath` `/tmp/tp2-data`, `DirectoryOrCreate`, monté sur `/data`).

```sh
kubectl apply -f 07-writer-host.yaml
kubectl get pod writer-host -o wide
minikube -p tp2 ssh -n <noeud> -- "ls -l /tmp/tp2-data/; tail -2 /tmp/tp2-data/log.txt"
minikube -p tp2 ssh -n <autre-noeud> -- ls -l /tmp/tp2-data/
```

Observé : `log.txt` sur le noeud du Pod, propriétaire `root:root` (le container tourne en `uid=0`). Sur l'autre noeud : `No such file or directory`.

![hostPath par noeud](screenshots/p7-02.png)

**Pourquoi le cours qualifie-t-il hostPath de « pas fiable » ? Que se passerait-il si le Pod était replanifié sur l'autre noeud ?**

Les données restent sur un seul noeud, sans réplication. Replanifié ailleurs, le Pod repart d'un répertoire vide.

**Quel risque de sécurité présente un Pod qui monterait `/` ou `/var/run` du noeud en hostPath ?**

- `/` : lecture/écriture de tout le noeud.
- `/var/run` : socket du runtime = lancer des containers privilégiés, root sur le noeud.

### 7.3 PersistentVolume et PersistentVolumeClaim : le serveur de fichiers

Voir [`07-pv-files.yaml`](manifests/07-pv-files.yaml), [`07-pvc-files.yaml`](manifests/07-pvc-files.yaml), [`07-files-deploy.yaml`](manifests/07-files-deploy.yaml).

```sh
kubectl apply -f 07-pv-files.yaml
kubectl get pv pv-files
kubectl apply -f 07-pvc-files.yaml
kubectl get pv,pvc
kubectl apply -f 07-files-deploy.yaml
kubectl get pods -l app=files -o wide
kubectl exec deploy/files -- sh -c 'echo "Procedure PRA v1" > /usr/share/nginx/html/pra.txt'
kubectl exec deploy/files -- curl -s localhost/pra.txt
kubectl delete pod -l app=files
kubectl get pods -l app=files -o wide
kubectl exec deploy/files -- curl -s localhost/pra.txt
```

Observé : PV `Available` → `Bound` (`CLAIM tp2/pvc-files`) dès la création de la PVC.

**La PVC demande 500Mi et le PV offre 1Gi : quelle capacité est réellement attribuée ?**

1Gi (`CAPACITY 1Gi` sur la PVC). La liaison est exclusive : la PVC prend le PV entier, le reste est perdu.

![Liaison PV/PVC](screenshots/p7-03.png)

**Le document a-t-il survécu ? Pourquoi, contrairement à l'exercice 7.1 ?**

Oui (4 suppressions, 4 fois `pra.txt` servi). Le PV a un cycle de vie indépendant du Pod, le nouveau Pod remonte la même PVC.

![Document persistant](screenshots/p7-04.png)

Limite vérifiée : le PV n'a pas de nodeAffinity. Avec `tp2-m02` cordonné, le Pod repart sur `tp2` où `/tmp/pv-files` n'existe pas : `pra.txt` en `404`.

![PV hostPath sur l'autre noeud](screenshots/p7-05.png)

*`tp2-m02` cordonné : le Pod repart sur `tp2`, le document n'y est pas.*

**Pourquoi un PV de type hostPath reste-t-il inadapté à un vrai cluster multi-noeuds ? Quels backends de stockage le cours cite-t-il ?**

Stockage local à un noeud, ni partagé ni répliqué. Il faut un stockage réseau : NFS, Ceph, iSCSI, disques cloud (EBS, Azure Disk, GCE PD).

**Bonus : créez une seconde PVC alors que le PV est déjà lié. Que se passe-t-il ?**

```sh
kubectl apply -f 07-pvc-files-2.yaml
kubectl get pvc
kubectl describe pvc pvc-files-2 | tail -3
```

`pvc-files-2` reste `Pending` : le seul PV `manual` est déjà lié, et la classe `manual` n'existe pas comme StorageClass (event `ProvisioningFailed: storageclass.storage.k8s.io "manual" not found`), donc rien n'est provisionné. Elle se liera dès qu'un PV compatible apparaîtra.

![Seconde PVC en attente](screenshots/p7-06.png)

## Partie 8 – Scheduling

### 8.1 nodeName

Voir [`08-pinned.yaml`](manifests/08-pinned.yaml) (`nodeName: tp2-m02`) et [`08-ghost.yaml`](manifests/08-ghost.yaml) (`nodeName: noeud-inexistant`).

```sh
kubectl apply -f 08-pinned.yaml
kubectl get pod pinned -o wide
kubectl apply -f 08-ghost.yaml
kubectl get pod ghost -o wide
kubectl get events --field-selector involvedObject.name=pinned
kubectl get events --field-selector involvedObject.name=ghost
```

**Quel est l'état du second Pod ? Le Scheduler est-il intervenu ?**

`ghost` reste `Pending`, `NODE noeud-inexistant`, sans aucun event. Le Scheduler n'intervient pas : `pinned` non plus n'a pas d'event `Scheduled`. Après environ 40 s, le PodGC supprime `ghost` (`pods "ghost" not found`).

![nodeName](screenshots/p8-01.png)

![ghost supprimé](screenshots/p8-02.png)

*`ghost` disparaît au bout de 40 s environ, supprimé par le PodGC.*

**Pourquoi le cours déconseille-t-il `nodeName` ?**

Il court-circuite le Scheduler (ni ressources, ni taints, ni affinités vérifiées) et lie le Pod au nom d'un noeud : si ce noeud disparaît, aucune bascule.

### 8.2 nodeSelector

Voir [`08-fast-app.yaml`](manifests/08-fast-app.yaml) et [`08-nvme.yaml`](manifests/08-nvme.yaml).

```sh
kubectl label node tp2-m02 disk=ssd
kubectl get nodes -L disk
kubectl apply -f 08-fast-app.yaml
kubectl get pods -l app=fast-app -o wide
kubectl apply -f 08-nvme.yaml
kubectl get pod nvme
kubectl describe pod nvme | sed -n '/Events/,$p'

kubectl label node tp2 disk=nvme
kubectl get pod nvme -o wide
kubectl get events --field-selector involvedObject.name=nvme
```

Les 3 Pods `fast-app` tournent sur `tp2-m02`.

**Dans quel état est le Pod `nvme` ? Quel message trouvez-vous dans ses events ?**

`Pending`, event `FailedScheduling` :

```
0/2 nodes are available: 2 node(s) didn't match Pod's node affinity/selector.
```

**Que se passe-t-il si vous ajoutez ensuite le label `disk=nvme` à un noeud ?**

Le Scheduler replace le Pod en attente sans autre action : `Scheduled ... to tp2`, `Running` en quelques secondes.

![nodeSelector disk=ssd](screenshots/p8-03.png)

![nvme en attente](screenshots/p8-04.png)

![nvme placé](screenshots/p8-05.png)

### 8.3 Node Affinity

Voir [`08-affinity-app.yaml`](manifests/08-affinity-app.yaml) (4 replicas, `required...` `environment in (prod,staging)`, `preferred...` `environment=prod` poids 100).

```sh
kubectl label node tp2 environment=prod
kubectl label node tp2-m02 environment=staging
kubectl get nodes -L environment
kubectl apply -f 08-affinity-app.yaml
kubectl get pods -l app=affinity-app -o wide
```

Observé : les 4 Pods sur `tp2`. La préférence n'est qu'un score : selon la charge, un Pod pourrait aller sur `tp2-m02`.

![nodeAffinity](screenshots/p8-06.png)

**Quelle est la différence entre une règle d'affinité obligatoire et une règle préférentielle ?**

- `required...` : filtre. Aucun noeud conforme : `Pending`.
- `preferred...` : score pondéré (`weight` 1-100). Le noeud conforme est favorisé, pas imposé.

**Quel avantage apporte nodeAffinity par rapport à nodeSelector ?**

`nodeSelector` : égalités en ET uniquement. `nodeAffinity` ajoute les opérateurs (`In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`), le OU entre `nodeSelectorTerms` et les préférences pondérées.

**Donnez un cas concret d'utilisation en infrastructure.**

Base de données : `disk in (ssd,nvme)` obligatoire, zone du datacenter principal préférée, repli sur le second site en cas de panne. Autres : charges GPU sur `gpu=true`, noeuds dédiés prod/staging.

**Bonus : que signifie la partie `IgnoredDuringExecution` ?**

```sh
kubectl label node tp2 environment-
kubectl get nodes -L environment
kubectl get pods -l app=affinity-app -o wide
kubectl scale deployment affinity-app --replicas=6
kubectl get pods -l app=affinity-app -o wide
```

La règle n'est évaluée qu'au placement. Observé : après retrait du label de `tp2`, les 4 Pods y restent `Running` ; les 2 nouveaux vont sur `tp2-m02` (`staging`), seul noeud encore conforme.

![Label retiré, Pods conservés](screenshots/p8-07.png)

![Nouveaux Pods sur staging](screenshots/p8-08.png)

Nettoyage :

```sh
kubectl delete -f 08-pinned.yaml -f 08-fast-app.yaml -f 08-nvme.yaml -f 08-affinity-app.yaml
kubectl label node tp2 environment- disk-
kubectl label node tp2-m02 environment- disk-
kubectl get nodes -L disk,environment
```

## Partie 9 – Défi intégration : le portail intranet

Manifests dans [`manifests/09-intranet/`](manifests/09-intranet/) :

- [`00-namespace.yaml`](manifests/09-intranet/00-namespace.yaml) : namespace `intranet`
- [`portal.yaml`](manifests/09-intranet/portal.yaml) : Deployment 2 replicas (init container qui génère `index.html` dans un emptyDir) + Service NodePort `30080`
- [`api.yaml`](manifests/09-intranet/api.yaml) : Deployment 3 replicas (requests/limits, readinessProbe, `maxUnavailable: 0`, `preStop` sleep 5 s) + Service ClusterIP
- [`files.yaml`](manifests/09-intranet/files.yaml) : PV `pv-intranet-files` (nodeAffinity `role=storage`) + PVC + Deployment (`nodeSelector: role=storage`, readinessProbe `tcpSocket`) + Service ClusterIP

Tous les objets portent `app: intranet` et `component: <portal|api|files>`.

La readinessProbe de `files` est en `tcpSocket` : un `httpGet /` répond `403` (pas d'`index.html` dans le PV), le Pod ne serait jamais Ready et le Service `files` n'aurait aucun endpoint.

```sh
kubectl label node tp2-m02 role=storage
kubectl apply -f 09-intranet/
kubectl config set-context --current --namespace=intranet
kubectl annotate deployment api kubernetes.io/change-cause="initial: whoami v1.10"
```

### 1. Composants Running/Ready

```sh
kubectl get all -l app=intranet -o wide
kubectl get pv,pvc
```

Observé : 2 `portal`, 3 `api`, 1 `files`, tous `1/1 Running` ; PVC `Bound` sur `pv-intranet-files`.

![Pods intranet](screenshots/p9-01.png)

![Services et Deployments intranet](screenshots/p9-02.png)

![PV et PVC intranet](screenshots/p9-03.png)

### 2. Portail via NodePort

Le réseau des noeuds n'est pas joignable depuis la machine (podman rootless, cf. 5.5) :

```sh
minikube -p tp2 ssh -- "curl -s http://192.168.58.2:30080"
minikube -p tp2 ssh -- "curl -s http://192.168.58.3:30080"
minikube -p tp2 service portal -n intranet --url
```

Observé : `<h1>Bienvenue sur l'intranet</h1><p>Servi par portal-...</p>` sur les deux noeuds ; l'URL de `minikube service` s'ouvre dans le navigateur.

![Portail via NodePort](screenshots/p9-04.png)

![Portail via minikube service](screenshots/p9-05.png)

*Haut : tunnel `minikube service`. Bas : page du portail via ce tunnel.*

### 3. Résolution DNS depuis un Pod portal

```sh
kubectl exec deploy/files -- sh -c 'echo "Procedure PRA v1" > /usr/share/nginx/html/pra.txt'
kubectl exec deploy/portal -c nginx -- curl -s http://api
kubectl exec deploy/portal -c nginx -- curl -s http://files/pra.txt
```

Observé : `Hostname: api-...` et `Procedure PRA v1`.

![DNS depuis portal](screenshots/p9-06.png)

### 4. Zéro downtime

```sh
# Terminal 2
kubectl run loop --image=busybox:1.36 -it --rm --restart=Never -- \
  sh -c 'while true; do echo "$(date +%T) $(wget -qO- -T 2 http://api | grep Hostname || echo ERREUR)"; sleep 0.2; done'

# Terminal 1 : image traefik/whoami:v1.11 dans 09-intranet/api.yaml
kubectl apply -f 09-intranet/
kubectl annotate deployment api kubernetes.io/change-cause="update: whoami v1.11"
kubectl rollout status deployment api
```

Observé : aucune ligne `ERREUR` ; les `Hostname` passent de l'ancien ReplicaSet au nouveau, entrelacés pendant la bascule.

Trois mécanismes :

- `maxUnavailable: 0` : la capacité ne baisse jamais.
- readinessProbe : un nouveau Pod ne reçoit du trafic qu'une fois prêt.
- `preStop` sleep 5 s : l'ancien Pod continue de répondre le temps que kube-proxy le retire des règles.

![Boucle d'appels](screenshots/p9-07.png)

*Terminal 2 : boucle d'appels à `api`, aucune ligne `ERREUR`.*

![Mise à jour de l'api](screenshots/p9-08.png)

### 5. Persistance

```sh
kubectl delete pod -l app=intranet,component=files
kubectl rollout status deployment files
kubectl get pods -l component=files -o wide
kubectl exec deploy/portal -c nginx -- curl -s http://files/pra.txt
```

Observé : nouveau Pod, toujours sur `tp2-m02`, `Procedure PRA v1` servi. Le PV ne peut être monté que sur `role=storage` (nodeAffinity du PV + nodeSelector du Pod) : pas de risque de `404` comme en 7.3.

![Persistance de files](screenshots/p9-09.png)

### 6. Placement

```sh
kubectl get nodes -L role
kubectl get pods -l component=files -o wide
minikube -p tp2 ssh -n tp2-m02 -- ls -l /tmp/pv-intranet-files
```

![Label role=storage](screenshots/p9-10.png)

### 7. Schéma réseau

```sh
kubectl get nodes -o wide
kubectl get pods -o wide
kubectl get svc
```

```mermaid
flowchart LR
  B[Navigateur] -->|"192.168.58.2:30080"| NP
  subgraph tp2["Noeud tp2 - 192.168.58.2 - podCIDR 10.244.0.0/24"]
    NP[kube-proxy iptables<br/>KUBE-NODEPORTS 30080<br/>DNAT]
    P1[portal-n54bl<br/>10.244.0.65]
    A1[api-q7qnl<br/>10.244.0.66]
  end
  subgraph m02["Noeud tp2-m02 - 192.168.58.3 - role=storage - podCIDR 10.244.1.0/24"]
    P2[portal-zwp6s<br/>10.244.1.112]
    A2[api-8zxzh<br/>10.244.1.114]
    A3[api-4jq26<br/>10.244.1.115]
    F[files-zfnbx<br/>10.244.1.116] --- PV[(pv-intranet-files<br/>/tmp/pv-intranet-files)]
  end
  NP -->|"Service portal<br/>10.100.239.181"| P1
  NP -.-> P2
  P1 -->|"Service api<br/>10.111.248.53"| A1
  P1 -.-> A2
  P1 -.-> A3
  P1 -->|"Service files<br/>10.98.14.169"| F
```

Chemin d'une requête navigateur : `192.168.58.2:30080` → règle `KUBE-NODEPORTS` du noeud → `KUBE-SVC` du Service `portal` (choix aléatoire) → DNAT vers `10.244.0.65:80` ou `10.244.1.112:80`, via le réseau kindnet si le Pod est sur l'autre noeud → réponse dé-NATée par conntrack.

### 8. Mise à jour ratée et rollback

```sh
# Boucle de l'étape 4 active ; image traefik/whoami:v9.99 dans 09-intranet/api.yaml
kubectl apply -f 09-intranet/
kubectl annotate deployment api kubernetes.io/change-cause="update: whoami v9.99 (KO)"
kubectl get pods -l component=api
kubectl get deployment api
kubectl rollout undo deployment api
kubectl rollout status deployment api
kubectl rollout history deployment api
```

Observé : un Pod `ErrImagePull`, `READY 3/3`, `UP-TO-DATE 1`, aucune `ERREUR` dans la boucle. Après `undo` : image `v1.11`, historique `1, 3, 4`.

![Mise à jour ratée](screenshots/p9-11.png)

![Rollback de l'api](screenshots/p9-12.png)

## Questions de révision

### 1. Pod vs Deployment : pourquoi ne jamais déployer de Pod « nu » en production ?

Un Pod nu n'a aucun contrôleur. S'il est supprimé ou évincé, ou si son noeud tombe, il n'est pas recréé. On ne peut ni le scaler, ni le mettre à jour sans coupure, ni revenir en arrière. Le Deployment apporte self-healing, scaling, rolling update et rollback.

### 2. ReplicaSet vs Deployment : quelle fonctionnalité le Deployment ajoute-t-il ?

La gestion des versions. Le Deployment crée un nouveau ReplicaSet à chaque changement du template et fait la bascule progressive (RollingUpdate ou Recreate). Il garde l'historique des révisions, permet le rollback et la pause/reprise d'un déploiement.

### 3. Labels : expliquez comment un Service et un ReplicaSet retrouvent « leurs » Pods.

Par un sélecteur de labels, sans lien direct par nom.

- ReplicaSet : `spec.selector.matchLabels` compte les Pods correspondants pour atteindre `replicas`. Il les marque avec une `ownerReference`.
- Service : `spec.selector`. Le contrôleur EndpointSlice liste en continu les Pods correspondants et Ready, et publie leurs IP comme endpoints. kube-proxy s'en sert pour écrire les règles.

### 4. Services : dressez un tableau comparatif ClusterIP / NodePort / LoadBalancer.

| | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| Accès | Interne au cluster | Externe via `<IP noeud>:<port>` | Externe via une IP dédiée |
| Adresse | IP virtuelle interne | ClusterIP + port 30000-32767 sur chaque noeud | ClusterIP + NodePort + IP externe |
| Prérequis | Aucun | Noeuds joignables | Fournisseur cloud ou MetalLB |
| Usage | Communication entre services (api, files) | Test, lab, accès simple | Exposition en production (souvent un Ingress Controller) |
| Limites | Pas d'accès externe | Ports hauts, IP des noeuds exposées, pas de HA côté client | Coût, une IP par Service |

### 5. Réseau : décrivez le trajet d'un paquet entre un Pod client et un Pod derrière un Service ClusterIP.

1. Le client résout `api` via CoreDNS (`10.96.0.10`) et obtient la ClusterIP.
2. Le paquet vers `ClusterIP:80` sort par l'`eth0` du Pod, traverse la paire veth et arrive dans le namespace réseau du noeud.
3. Netfilter (`PREROUTING`) passe par `KUBE-SERVICES` → `KUBE-SVC-*` (choix aléatoire) → `KUBE-SEP-*`. DNAT vers `PodIP:80`, mémorisé par conntrack.
4. Routage : Pod cible sur le même noeud, livraison directe par sa veth. Sur l'autre noeud, la route kindnet vers son podCIDR envoie le paquet à l'IP de ce noeud, qui le livre au Pod.
5. La réponse revient par le chemin inverse. Conntrack remplace l'IP source du Pod par la ClusterIP : le client croit parler au Service.

### 6. Volumes : classez emptyDir, hostPath et PV/PVC selon leur durée de vie.

1. **emptyDir** : durée de vie du Pod. Survit aux redémarrages de containers, supprimé avec le Pod.
2. **hostPath** : durée de vie du noeud. Survit au Pod, mais reste lié à un noeud et perdu si le Pod change de noeud.
3. **PV/PVC** : indépendant des Pods et, avec un backend réseau, des noeuds. Le PV survit même à la suppression de la PVC avec `reclaimPolicy: Retain`.

### 7. Scheduling : nodeName, nodeSelector, nodeAffinity : avantages et limites de chacun.

| | Avantages | Limites |
|---|---|---|
| `nodeName` | Simple, placement immédiat, fonctionne sans Scheduler | Contourne le Scheduler (ressources, taints), lié à un nom de noeud, pas de bascule |
| `nodeSelector` | Simple, par labels, passe par le Scheduler | Égalités en ET uniquement, pas de préférence : `Pending` si aucun noeud ne correspond |
| `nodeAffinity` | Opérateurs complexes (`In`, `NotIn`, `Exists`, `Gt` etc) | Syntaxe verbeuse, `IgnoredDuringExecution` : pas de replanification si les labels changent |

### 8. Architecture : décrivez le chemin complet de l'application d'un manifest de Deployment jusqu'au démarrage du container.

1. `kubectl apply` envoie le manifest à l'**API Server** : authentification, autorisation RBAC, admission controllers, validation du schéma.
2. L'objet Deployment est persisté dans **etcd**.
3. Le **contrôleur Deployment** (Controller Manager), notifié par watch, crée un ReplicaSet.
4. Le **contrôleur ReplicaSet** crée les Pods, avec `nodeName` vide.
5. Le **Scheduler** voit les Pods non assignés. Il filtre les noeuds (ressources, sélecteurs, affinités, taints), les score, puis écrit le binding (`nodeName`).
6. Le **kubelet** du noeud choisi voit le Pod qui lui est assigné. Via le CRI (**containerd**), il crée le sandbox (`pause`).
7. Le **plugin CNI** (kindnet) crée la veth et attribue l'IP du podCIDR.
8. Le kubelet tire les images, lance les init containers puis les containers, et monte les volumes.
9. Les probes passent : le Pod devient Ready. Le contrôleur EndpointSlice l'ajoute aux Services et kube-proxy met à jour les règles sur chaque noeud.

## Nettoyage

```sh
kubectl delete namespace tp2 prod intranet
kubectl get pv
kubectl delete pv pv-files pv-intranet-files --ignore-not-found
minikube -p tp2 ssh -n tp2-m02 -- sudo rm -rf /tmp/pv-files /tmp/pv-intranet-files /tmp/tp2-data
kubectl label node tp2-m02 role-
minikube stop -p tp2
minikube delete -p tp2
```
