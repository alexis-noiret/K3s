# ☸️ Kubernetes - Cluster K3s

![Technology](https://img.shields.io/badge/Technology-K3s%20v1.37-FFC61C?logo=k3s&logoColor=black)
![OS](https://img.shields.io/badge/OS-Debian%2013-A81D33?logo=debian&logoColor=white)
![Hyperviseur](https://img.shields.io/badge/Hyperviseur-VMware%20Workstation-607078?logo=vmware&logoColor=white)
![Project](https://img.shields.io/badge/Project-La%20Plateforme-0F1B2D)
![Focus](https://img.shields.io/badge/Focus-HA%20%26%20S%C3%A9curit%C3%A9-2F6FED)

> Cluster K3s de 3 nœuds : installation, mise en cluster, haute disponibilité, stockage persistant NFS, ConfigMaps, Secrets, RBAC et Helm.

Projet réalisé en solo dans le cadre du Bachelor IT Cybersécurité de La Plateforme. Chaque étape est documentée avec ses commandes, ses preuves et les problèmes rencontrés, avec un regard sécurité sur chaque brique.

---

## 🖥️ Environnement

| Élément | Valeur |
|---|---|
| Hyperviseur | VMware Workstation, réseau NAT `192.168.109.0/24` (passerelle `.2`) |
| VM | 3 × Debian 13 (trixie) sans GUI, clonées depuis une VM de base |
| Nœuds | `kubes-01` (`.11`, control-plane + NFS) · `kubes-02` (`.12`, worker) · `kubes-03` (`.13`, worker) |
| Kubernetes | K3s v1.37.3+k3s1, containerd 2.3.7 |
| Stockage | Serveur NFS sur `kubes-01`, export `/srv/nfs` |
| Helm | Helm 4, chart `podinfo` |
| Poste d'administration | Laptop, accès SSH aux 3 VM |

## 📚 Sommaire

- [Job 01 - Trois VM Debian et K3s](#job-01---trois-vm-debian-et-k3s)
- [Job 02 - Applications conteneurisées](#job-02---applications-conteneurisées)
- [Job 03 - Création du cluster](#job-03---création-du-cluster)
- [Job 04 - Haute disponibilité](#job-04---haute-disponibilité)
- [Job 05 - Stockage persistant](#job-05---stockage-persistant)
- [Job 06 - ConfigMaps](#job-06---configmaps)
- [Job 07 - Secret MariaDB](#job-07---secret-mariadb)
- [Job 08 - RBAC](#job-08---rbac)
- [Job 09 - Helm](#job-09---helm)
- [Bonus - K3s, Docker ou Docker Swarm ?](#bonus---k3s-docker-ou-docker-swarm-)
- [Limites assumées](#️-limites-assumées)
- [Structure du dépôt](#-structure-du-dépôt)
- [Compétences démontrées](#-compétences-démontrées)

---

## Job 01 - Trois VM Debian et K3s

> **Consigne :** créer 3 VM Debian sans GUI (`kubes-01`, `kubes-02`, `kubes-03`) et installer K3s sur chacune.

Après clonage, chaque VM reçoit sa propre identité (en root) :

```bash
NOM=kubes-01
rm -f /etc/machine-id /var/lib/dbus/machine-id
systemd-id128 new > /etc/machine-id
ln -sf /etc/machine-id /var/lib/dbus/machine-id
hostnamectl set-hostname $NOM
sed -i "/^127\.0\.1\.1/c\127.0.1.1\t$NOM" /etc/hosts
rm -f /etc/ssh/ssh_host_* && ssh-keygen -A && systemctl restart ssh
```

IP fixe calculée à partir du hostname (`kubes-01` → `.11`), `/etc/hosts` commun et DNS :

```bash
IP=192.168.109.1${HOSTNAME: -1}
cat > /etc/network/interfaces <<EOT
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

allow-hotplug ens33
iface ens33 inet static
    address $IP/24
    gateway 192.168.109.2
EOT

cat >> /etc/hosts <<EOT
192.168.109.11  kubes-01.local kubes-01
192.168.109.12  kubes-02.local kubes-02
192.168.109.13  kubes-03.local kubes-03
EOT

printf 'nameserver 192.168.109.2\nnameserver 1.1.1.1\n' > /etc/resolv.conf
```

Installation de K3s en mode serveur sur chaque VM :

```bash
curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644
kubectl get nodes -o wide
```

![Job 01](docs/captures/job01-nodes.png)
*Chaque VM est un cluster K3s indépendant à un seul nœud.*

### Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| Même `machine-id` sur les 3 VM | Clonage de la VM de base | Régénération avec `systemd-id128 new` |
| `ssh.service` en échec | Clés hôte absentes sur la VM de base | `ssh-keygen -A`, puis clés régénérées sur chaque clone |
| `Échec temporaire dans la résolution du nom` | Passage en IP fixe : plus de DHCP pour remplir `/etc/resolv.conf` | `resolv.conf` écrit à la main |

### À retenir

- Un clone copie l'identité de la machine : `machine-id`, clés SSH, hostname.
- Sans `resolvconf`, la directive `dns-nameservers` d'`/etc/network/interfaces` est ignorée.
- `--write-kubeconfig-mode 644` rend le kubeconfig admin lisible par tous : confort de labo, à proscrire en production.

---

## Job 02 - Applications conteneurisées

> **Consigne :** déployer nginx, Apache et MySQL/MariaDB sur chaque VM.

Manifeste [`manifests/job02-apps.yaml`](manifests/job02-apps.yaml) : namespace `apps`, un Deployment et un Service par application.

| Application | Image | Service |
|---|---|---|
| nginx | `nginx:stable` | NodePort `30080` |
| Apache | `httpd:2.4` | NodePort `30081` |
| MariaDB | `mariadb:11` | ClusterIP `3306` (interne au cluster) |

```bash
kubectl apply -f manifests/job02-apps.yaml
curl -s localhost:30080 | grep -i title     # Welcome to nginx!
curl -s localhost:30081                     # It works!
kubectl -n apps exec deploy/mariadb -- mariadb -uroot -p<MDP> -e "SELECT VERSION();"
```

![Job 02](docs/captures/job02-apps.png)
*Les 3 applications en `Running` sur les 3 VM.*

### Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| Ports 80 et 443 indisponibles | Réservés par Traefik, l'ingress fourni avec K3s | Exposition en NodePort |

### À retenir

- Docker est présent sur la VM de base, mais un conteneur lancé avec `docker run` n'apparaît pas dans `kubectl` : K3s a son propre containerd.
- Le mot de passe MariaDB est en clair dans ce manifeste : c'est l'état « avant » du Job 07.

---

## Job 03 - Création du cluster

> **Consigne :** créer le cluster K3s avec un master et deux workers, puis vérifier les applications.

```bash
# sur kubes-01
cat /var/lib/rancher/k3s/server/node-token

# sur kubes-02 et kubes-03
/usr/local/bin/k3s-uninstall.sh
curl -sfL https://get.k3s.io | K3S_URL=https://kubes-01:6443 K3S_TOKEN=<TOKEN> sh -

# sur kubes-01
kubectl label node kubes-02 kubes-03 node-role.kubernetes.io/worker=worker
kubectl get nodes
kubectl -n apps get pods -o wide
```

![Job 03](docs/captures/job03-cluster.png)
*3 nœuds `Ready` : un control-plane, deux workers.*

### Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| `connection to the server localhost:8080 was refused` sur un worker | Un agent n'a ni API server ni kubeconfig | Administration depuis `kubes-01` uniquement |

### À retenir

- Seules les applications du master ont survécu : chaque VM avait sa propre base, et un worker ne stocke aucun état.
- Le token d'enregistrement permet à n'importe quelle machine de rejoindre le cluster. Il est masqué sur les captures et absent de ce dépôt.

---

## Job 04 - Haute disponibilité

> **Consigne :** supprimer les applications, les réinstaller avec des replicas, puis tester la HA en arrêtant un worker.

Manifeste [`manifests/job04-ha.yaml`](manifests/job04-ha.yaml) :

- nginx et Apache : `replicas: 3`, avec `topologySpreadConstraints` (un pod par nœud, en préférence `ScheduleAnyway`) ;
- tolérances `unreachable` et `not-ready` à **30 s** au lieu de 300 s par défaut ;
- MariaDB : 1 replica, stratégie `Recreate`.

```bash
kubectl delete -f manifests/job02-apps.yaml
kubectl apply -f manifests/job04-ha.yaml
```

Test : extinction de `kubes-02`, avec 3 terminaux sur `kubes-01`.

```bash
while true; do echo "$(date +%T) $(curl -s -m 2 -o /dev/null -w '%{http_code}' localhost:30080)"; sleep 1; done
kubectl -n apps get pods -o wide -w
watch -n2 kubectl get nodes
```

| Temps | Observation |
|---|---|
| 0 s | `kubes-02` s'éteint. Environ une requête sur trois part encore vers ses pods |
| ≈ 40 s | Nœud `NotReady` : ses pods sont retirés du Service |
| ≈ 70 s | Tolérance expirée : pods recréés sur `kubes-01` et `kubes-03` |
| ≈ 90 s | nginx, Apache et MariaDB tournent ailleurs, toutes les réponses en `200` |

![Job 04](docs/captures/job04-ha.png)
*Pods de `kubes-02` recréés sur les nœuds restants.*

### Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| Sonde bloquée 2 min après l'extinction | Requête envoyée à un pod mort, `curl` sans timeout | `curl -m 2` |
| `kubes-02` vide après son retour | Kubernetes ne rééquilibre pas automatiquement | `kubectl -n apps rollout restart deploy nginx apache` |

### À retenir

- La HA n'est pas instantanée : il y a une fenêtre de détection d'environ 40 s, réglable avec `node-monitor-grace-period`.
- 3 replicas de MariaDB dans un Deployment donneraient 3 bases indépendantes et des données incohérentes. Une vraie HA de base passe par un StatefulSet avec réplication (Galera).
- `ScheduleAnyway` rend la répartition imparfaite pendant un rollout, mais garantit que les replicas sont recréés quand un nœud tombe.

---

## Job 05 - Stockage persistant

> **Consigne :** mettre en place un stockage persistant pour nginx et MariaDB.

Le stockage `local-path` fourni par K3s est lié à un nœud, ce qui contredit la HA du Job 04. J'ai donc mis en place un serveur NFS sur `kubes-01`.

```bash
# kubes-01
apt install -y nfs-kernel-server
mkdir -p /srv/nfs/nginx /srv/nfs/mariadb
echo '/srv/nfs 192.168.109.0/24(rw,sync,no_subtree_check,no_root_squash)' >> /etc/exports
exportfs -ra

# kubes-02 et kubes-03
apt install -y nfs-common
showmount -e kubes-01
```

Manifeste [`manifests/job05-storage.yaml`](manifests/job05-storage.yaml) : PV statiques `pv-nginx` (1 Gi, **RWX**) et `pv-mariadb` (2 Gi, **RWO**), PVC associés, Deployments montant les volumes.

Preuve de persistance :

```bash
kubectl -n apps exec deploy/mariadb -- mariadb -uroot -p<MDP> -e "CREATE DATABASE preuve; CREATE TABLE preuve.t(msg VARCHAR(50)); INSERT INTO preuve.t VALUES('survit au redemarrage');"
kubectl -n apps delete pod -l app=mariadb
kubectl -n apps rollout status deploy mariadb
kubectl -n apps exec deploy/mariadb -- mariadb -uroot -p<MDP> -e "SELECT * FROM preuve.t;"
# survit au redemarrage
```

![Job 05](docs/captures/job05-persistance.png)
*PV et PVC `Bound`, données intactes après suppression du pod.*

### À retenir

- Les 3 replicas nginx servent le même `index.html` : une modification sur le NFS est visible tout de suite, sans redémarrage.
- Voir [Limites assumées](#️-limites-assumées) pour les risques du NFS.

---

## Job 06 - ConfigMaps

> **Consigne :** gérer la configuration des applications avec des ConfigMaps.

- `nginx-conf` : `default.conf` avec un en-tête `X-Cluster` et une route `/health` ;
- `mariadb-conf` : `custom.cnf` avec `max_connections = 250` et l'encodage `utf8mb4`.

```bash
kubectl apply -f manifests/job06-configmaps.yaml
kubectl -n apps patch deploy nginx   --patch-file manifests/job06-patch-nginx.yaml
kubectl -n apps patch deploy mariadb --patch-file manifests/job06-patch-mariadb.yaml

curl -sI localhost:30080 | grep X-Cluster
curl -s localhost:30080/health
kubectl -n apps exec deploy/mariadb -- mariadb -uroot -p<MDP> -e "SHOW VARIABLES WHERE Variable_name IN ('max_connections','character_set_server');"
```

Modification de la configuration sans reconstruire l'image :

```bash
sed -i 's/k3s-alexis/k3s-demo/' manifests/job06-configmaps.yaml
kubectl apply -f manifests/job06-configmaps.yaml
kubectl -n apps rollout restart deploy nginx
curl -sI localhost:30080 | grep X-Cluster      # X-Cluster: k3s-demo
```

![Job 06](docs/captures/job06-configmaps.png)
*En-tête personnalisé, `max_connections` à 250 et `utf8mb4` (par défaut : 151 et `latin1`).*

### Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| `vi: can't read user input` | Bloc de commandes collé dans `kubectl edit` | Modification du fichier YAML puis `kubectl apply` |

### À retenir

- Les patches ajoutent le montage du ConfigMap sans toucher aux volumes NFS : Kubernetes fusionne les volumes par leur nom.
- nginx ne recharge pas sa configuration tout seul : le fichier monté se met à jour en une minute environ, mais il faut redémarrer les pods.

---

## Job 07 - Secret MariaDB

> **Consigne :** activer un Secret pour le conteneur MariaDB.

`MARIADB_ROOT_PASSWORD` ne sert qu'à la première initialisation. Les données étant persistées sur le NFS, le mot de passe est d'abord changé dans MariaDB, puis stocké dans le Secret.

```bash
PASS=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 24)
kubectl -n apps exec deploy/mariadb -- mariadb -uroot -p<ANCIEN_MDP> -e "ALTER USER IF EXISTS 'root'@'%' IDENTIFIED BY '$PASS'; ALTER USER IF EXISTS 'root'@'localhost' IDENTIFIED BY '$PASS'; FLUSH PRIVILEGES;"
kubectl -n apps create secret generic mariadb-secret --from-literal=root-password="$PASS"
kubectl -n apps patch deploy mariadb --patch-file manifests/job07-patch-mariadb.yaml
```

Le patch remplace la valeur en clair par `valueFrom.secretKeyRef`. `value: null` supprime l'ancienne valeur.

```bash
kubectl -n apps exec deploy/mariadb -- sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -e "SELECT * FROM preuve.t;"'   # OK
kubectl -n apps exec deploy/mariadb -- mariadb -uroot -p<ANCIEN_MDP> -e "SELECT 1;"                                     # ERROR 1045
```

![Job 07](docs/captures/job07-secret.png)
*Le Deployment référence le Secret, l'ancien mot de passe est refusé.*

### Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| Ancien mot de passe toujours visible dans le Deployment | Annotation `last-applied-configuration` de `kubectl apply` | `kubectl -n apps annotate deploy mariadb kubectl.kubernetes.io/last-applied-configuration-` |

### À retenir

- Un Secret n'est pas chiffré : `base64 -d` suffit à le lire. Les vraies protections sont le RBAC (Job 08) et le chiffrement au repos (`k3s secrets-encrypt`).
- Le mot de passe n'apparaît dans aucun fichier du dépôt : il est créé avec `--from-literal`.

---

## Job 08 - RBAC

> **Consigne :** mettre en place des règles RBAC.

Manifeste [`manifests/job08-rbac.yaml`](manifests/job08-rbac.yaml) :

| Compte de service | Peut | Ne peut pas |
|---|---|---|
| `lecteur` | Lire pods, logs, services, configmaps, PVC et deployments dans `apps` | Lire les Secrets, supprimer, agir hors de `apps` |
| `deployeur` | Lecture, plus `update`, `patch` et `scale` des Deployments | Supprimer un Deployment, lire les Secrets |

Simulation, puis test avec un vrai jeton :

```bash
kubectl auth can-i get secrets -n apps --as=system:serviceaccount:apps:lecteur   # no

TOKEN=$(kubectl -n apps create token lecteur --duration=1h)
K="kubectl --kubeconfig=/dev/null --server=https://127.0.0.1:6443 --certificate-authority=/var/lib/rancher/k3s/server/tls/server-ca.crt --token=$TOKEN"
$K auth whoami                       # system:serviceaccount:apps:lecteur
$K -n apps get pods                  # OK
$K -n apps get secrets               # Forbidden
$K -n apps delete pod -l app=nginx   # Forbidden
```

![Job 08](docs/captures/job08-rbac.png)
*Lecture autorisée, accès aux Secrets et suppression refusés.*

### Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| Le jeton `lecteur` pouvait lire les Secrets et supprimer des pods | En root, kubectl envoyait aussi le certificat admin du kubeconfig, authentifié en premier | `--kubeconfig=/dev/null`, vérification avec `auth whoami` |

### À retenir

- `/etc/rancher/k3s/k3s.yaml` donne un accès admin complet au cluster.
- Un test de sécurité peut réussir pour de mauvaises raisons : toujours vérifier l'identité utilisée.

---

## Job 09 - Helm

> **Consigne :** installer Helm, puis rechercher, installer, personnaliser, mettre à jour et désinstaller des applications avec des charts.

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh && ./get_helm.sh
echo 'export KUBECONFIG=/etc/rancher/k3s/k3s.yaml' >> ~/.bashrc

helm repo add podinfo https://stefanprodan.github.io/podinfo
helm search repo podinfo
helm install demo podinfo/podinfo --version 7.0.0 -n helm-demo --create-namespace -f helm/job09-values-v1.yaml
helm upgrade demo podinfo/podinfo --version 7.0.0 -n helm-demo -f helm/job09-values-v2.yaml
helm rollback demo 1 -n helm-demo
helm history demo -n helm-demo
helm uninstall demo -n helm-demo
```

| Révision | Action | Résultat |
|---|---|---|
| 1 | `install` avec `values-v1` | 2 replicas, page bleue, NodePort `30090` |
| 2 | `upgrade` avec `values-v2` | 3 replicas, page verte |
| 3 | `rollback` vers la 1 | Retour à la v1 |
| - | `uninstall` | Release supprimée |

![Job 09](docs/captures/job09-helm.png)
*Historique des révisions de la release `demo`.*

### À retenir

- K3s utilise déjà Helm en interne : `helm list -A` affiche `traefik`, `traefik-crd` et `gateway-api-crd`.
- Chaque révision est stockée dans un Secret du namespace, ce qui permet le retour arrière en une commande.
- Pendant un upgrade, l'ancienne et la nouvelle version coexistent quelques secondes : attendre `kubectl rollout status` avant de tester.

---

## Bonus - K3s, Docker ou Docker Swarm ?

| Critère | Docker | Docker Swarm | K3s |
|---|---|---|---|
| Périmètre | Un seul hôte | Cluster intégré à Docker | Kubernetes certifié, allégé |
| HA | Non, simple politique de redémarrage | Services répliqués | Replicas, tolérances, répartition |
| Stockage | Volumes locaux | Volumes locaux ou plugins | PV, PVC, StorageClasses |
| Sécurité | Socket Docker = root | Secrets chiffrés au repos | RBAC fin, chiffrement en option |
| Écosystème | Compose | Limité, peu d'évolutions | Helm et l'écosystème Kubernetes |
| Quand l'utiliser | Dev, CI, un serveur | Petite équipe déjà sur Docker, HA simple | Edge, labo, petite production, apprendre Kubernetes |

---

## ⚠️ Limites assumées

- **`kubes-01` est un point unique de défaillance** : il porte le control plane et le stockage NFS. En production : 3 serveurs avec etcd embarqué et un stockage distribué (Longhorn, Ceph) ou un NAS dédié.
- **`no_root_squash`** : root sur un client NFS est root sur le partage.
- **Base de données sur NFS** : acceptable en labo, déconseillée en production.
- **Kubeconfig en mode 644** : choisi pour le confort du labo.
- Les manifestes des Jobs 02 à 05 contiennent l'ancien mot de passe de labo, conservé pour montrer l'état « avant » du Job 07. Il a été changé et ne fonctionne plus.

## 📁 Structure du dépôt

```
k3s/
├── README.md
├── .gitignore
├── manifests/
│   ├── job02-apps.yaml
│   ├── job04-ha.yaml
│   ├── job05-storage.yaml
│   ├── job06-configmaps.yaml
│   ├── job06-patch-nginx.yaml
│   ├── job06-patch-mariadb.yaml
│   ├── job07-patch-mariadb.yaml
│   └── job08-rbac.yaml
├── helm/
│   ├── job09-values-v1.yaml
│   └── job09-values-v2.yaml
└── docs/
    └── captures/
```

## 🎯 Compétences démontrées

- **Administrer et sécuriser les infrastructures systèmes** : préparation de 3 VM Debian (identité, réseau, SSH), serveur NFS, RBAC au moindre privilège, Secret avec rotation du mot de passe, détection d'une fuite dans les annotations.
- **Administrer et sécuriser les infrastructures virtualisées** : cluster K3s de 3 nœuds sous VMware, haute disponibilité testée par l'extinction d'un worker, stockage persistant partagé, déploiement par Helm avec historique et retour arrière.
- **Mettre en œuvre et optimiser la supervision des infrastructures** : suivi de l'état des nœuds et des pods pendant une panne, sonde HTTP avec timeout, mesure de la fenêtre de détection et réglage des tolérances.

---

## 👤 Auteur

**Alexis Noiret** — Bachelor IT Cybersécurité, La Plateforme

- 🌐 Portfolio : [alexis-noiret.students-laplateforme.io](https://alexis-noiret.students-laplateforme.io)
- 💻 GitHub : [github.com/alexis-noiret](https://github.com/alexis-noiret)
