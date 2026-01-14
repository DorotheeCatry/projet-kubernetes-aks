# REPONSES AUX QUESTIONS

## Volume et Persistance

### 1. Quel est le rôle d’un volume dans un déploiement Kubernetes ?

Par défaut, le système de fichiers d'un conteneur est ***éphémère*** : si le conteneur redémarre ou plante, il repart de zéro avec un disque vierge. Le rôle principal d'un volume est de **découpler les données du cycle de vie du conteneur**.

Il remplit deux fonctions critiques :

* **La Persistance :** Il offre un ***espace de stockage qui survit*** à la destruction, au redémarrage ou au déplacement du Pod. C'est la *"mémoire à long terme"* de l'application.
* **Le Partage :** Il permet à plusieurs conteneurs au sein d'un même Pod de ***partager des fichiers*** (exemple : `emptyDir`) ou d'accéder au système de fichiers du nœud hôte (`hostPath`).

### 2. Que signifie la mention `storageClassName` dans un PVC, et que peut-elle impliquer côté cloud ?

Ce champ définit la **"Classe de Stockage"**, c'est-à-dire les règles, les performances et la ***Qualité de Service (QoS)*** du disque demandé. Elle active le ***provisionnement dynamique***.

Côté Cloud Provider (Azure, AWS, GCP), cela déclenche automatiquement un pilote **CSI (Container Storage Interface)** qui commande le matériel physique adéquat :

* **`default`** ou **`managed-csi`** : Généralement mappé sur un disque **Standard HDD ou SSD** (moins cher).
* **`managed-premium`** : Mappé sur un disque **SSD Premium** (haute performance, plus coûteux).

### 3. Que se passe-t-il si le pod MySQL disparaît ?

Dans une architecture avec persistance (ex: StatefulSet), voici le cycle de résilience :

1. Le Pod meurt (panne ou suppression).
2. Le **Contrôleur Kubernetes** détecte la perte et planifie un nouveau Pod.
3. Le nouveau Pod ***"monte" (s'attache à)*** le même **PersistentVolume** (le même disque Azure) que le précédent.
4. La base de données redémarre et retrouve ses tables et données ***intactes***.

> **Note :** Sans volume persistant, toutes les données auraient été définitivement perdues. Le volume assure la **continuité du service**.

### 4. Qu’est-ce qui relie un PersistentVolumeClaim (PVC) à un volume physique ?

L'objet qui fait le lien est le **PersistentVolume (PV)**. Il agit comme un **pont** ou une abstraction entre la demande logique et le stockage réel.

* **PVC (Claim) :** C'est votre **demande** ("Je veux un ticket pour 1 Go de stockage").
* **PV (Volume) :** C'est la **ressource réelle** (Le disque physique Azure).

Kubernetes effectue une opération de ***Binding*** (liaison) pour connecter votre demande (PVC) à une ressource disponible (PV) qui correspond aux critères de taille et d'accès.

### 5. Comment le cluster gère-t-il la création ou la suppression du stockage sous-jacent ?

Le cluster automatise cela grâce au **Provisionnement Dynamique** et aux politiques de réclamation.

* **À la Création :** Lorsqu'un PVC est créé avec une `StorageClass`, le cluster appelle l'API du fournisseur Cloud (ex: Azure) via le pilote CSI pour ***créer physiquement le disque*** à la volée.
* **À la Suppression :** Le comportement dépend de la `reclaimPolicy` du PV :
* ***Delete*** : Le disque physique est **détruit** sur le Cloud (pour arrêter la facturation).
* ***Retain*** : Le disque est **conservé** (désattaché mais non supprimé) pour permettre une récupération manuelle des données.

---

## Ingress et Health Probe

### 1. À quoi sert un Ingress dans Kubernetes ?

L'Ingress est un **routeur HTTP/HTTPS intelligent** de niveau 7 (couche application).

Son rôle est d'agir comme un ***point d'entrée unique*** pour le cluster. Au lieu de payer pour un LoadBalancer coûteux par service, l'Ingress reçoit tout le trafic et distribue le "courrier" vers les bons services internes en fonction de l'URL demandée (ex: `site.com/api` vers l'API, `site.com/front` vers le Frontend).

### 2. Quelle différence y a-t-il entre un Ingress et un Ingress Controller ?

C'est la différence entre la **loi** et le **policier** :

* **L'Ingress (L'objet YAML) :** C'est une **règle de configuration**. C'est un document passif qui dit *"Si l'utilisateur demande /api, envoie vers le service API"*.
* **L'Ingress Controller (Le logiciel) :** C'est le **moteur d'exécution** (souvent Nginx, Traefik, HAProxy). C'est un programme actif qui surveille les fichiers Ingress et ***applique réellement les règles de routage*** sur le réseau. Sans Controller, l'objet Ingress est inutile.

### 3. À quoi sert un health probe dans une architecture de déploiement ?

Les sondes de santé (Health Probes) sont un mécanisme d'***auto-réparation*** et de ***fiabilité***.

Elles permettent à Kubernetes de vérifier l'état réel de l'application, et non juste si le conteneur est allumé. Une application peut être plantée (deadlock) tout en ayant son processus actif. Les sondes permettent de redémarrer un pod malade (**Liveness**) ou de ne pas lui envoyer de trafic tant qu'il n'est pas prêt (**Readiness**).

### 4. Quelle est la relation entre le chemin défini dans l’annotation du probe et les routes réellement exposées par l’application ?

Il doit y avoir une **correspondance stricte et exacte**.

Si votre YAML configure une sonde sur le chemin `/health`, votre code applicatif (Python, Node, etc.) **DOIT** exposer une route `@app.get('/health')` qui renvoie un code HTTP **200 OK**.
Si cette route n'existe pas ou renvoie une erreur (404, 500), Kubernetes considérera l'application comme défaillante et la redémarrera en boucle (**CrashLoopBackOff**).

### 5. Comment mettre en place un chemin de préfixe (ex. `/votre_namespace`) dans l’Ingress, et quelle configuration doit être ajustée ?

C'est une problématique de **réécriture d'URL (URL Rewriting)**.

* **Le Problème :** L'Ingress reçoit `/votre_namespace/clients`. Il route vers l'API. Mais l'API, elle, ne connaît que `/clients`. Si elle reçoit le préfixe complet, elle répondra **404 Not Found**.
* **La Solution :** On utilise une annotation spécifique au contrôleur (ex: pour Nginx) :
`nginx.ingress.kubernetes.io/rewrite-target: /$2`
Cela permet à l'Ingress de ***"nettoyer" l'URL*** (enlever le préfixe `/votre_namespace`) avant de transmettre la requête propre à l'application.

### 6. Comment le contrôleur d’ingress décide-t-il si un service est “sain” ou non ?

L'Ingress ne sonde pas les Pods directement, il se fie à la liste des **Endpoints** du Service Kubernetes.

Cette liste est pilotée par la **Readiness Probe** :

1. Si la sonde **Readiness** d'un Pod échoue, Kubernetes retire l'adresse IP de ce Pod de la liste des Endpoints du Service.
2. L'Ingress Controller détecte ce changement immédiatement.
3. Il ***coupe le trafic public*** vers ce Pod spécifique jusqu'à ce qu'il redevienne sain.
