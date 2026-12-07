# Rendu — Atelier Kubernetes

**Nom / Prénom :** ABOUKHASSIB Tahir
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds. `k3d-lab-server-0` est le **control plane** (master) : il héberge l'API Server, le scheduler, le controller-manager et la base d'état du cluster, et décide où placer les pods. `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les **workers** qui exécutent les pods. Sur un cluster vide, le namespace `kube-system` contient déjà coredns, traefik/svclb-traefik, metrics-server et local-path-provisioner.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > Un conteneur par nœud (`k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1`, image `rancher/k3s`) plus `k3d-lab-serverlb`, le load balancer qui publie le port 8081. Dans k3d, un nœud est donc **un conteneur Docker qui exécute k3s**.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un **Deployment** `web`, qui crée un **ReplicaSet** `web-xxxx`, qui crée un **Pod** `web-xxxx-yyyy`. Le **Service** `web` vient de `kubectl expose`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod a été recréé immédiatement avec un autre nom. Le ReplicaSet maintient 1 réplica : il détecte l'écart entre état désiré et état réel et le corrige (boucle de réconciliation, auto-réparation).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Le système de fichiers d'un conteneur est **éphémère** : le nouveau pod repart de l'image `nginx` d'origine, la modification faite avec `exec` est perdue.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Un `port-forward` vers un Service s'attache en réalité à **un seul pod**, choisi au lancement. Quand ce pod disparaît, le tunnel perd sa cible (« lost connection to pod ») et ne bascule pas vers le nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` est **impératif** : il crée une ressource et échoue si elle existe. `apply -f` est **déclaratif** : il compare le YAML à l'état du cluster et crée ou met à jour ce qui diffère. Il est rejouable (idempotent) et le fichier versionné dans Git devient la source de vérité.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il sélectionne par labels (`app: site`) les pods qui reçoivent le trafic ; Kubernetes en déduit les **endpoints**. Si aucun pod ne correspond, le Service n'a aucun endpoint et les requêtes échouent, alors que le Service existe.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-54dbc4f754-5wbxq   1/1     Running   0          16m   10.42.2.8   k3d-lab-agent-1    <none>           <none>
   site-54dbc4f754-f2xzf   1/1     Running   0          16m   10.42.0.8   k3d-lab-agent-0    <none>           <none>
   site-54dbc4f754-tl876   1/1     Running   0          16m   10.42.1.9   k3d-lab-server-0   <none>           <none>
   ```
   > Le scheduler répartit les réplicas sur plusieurs nœuds pour qu'une panne de nœud ne coupe pas le service.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > `ErrImagePull` puis `ImagePullBackOff`. `kubectl describe pod -l app=site` (section Events) donne la cause : *manifest for nginx:9.99 not found*, ce tag n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Le rolling update ne supprime les anciens pods que lorsque les nouveaux sont prêts ; le nouveau pod n'est jamais devenu Ready, donc les anciens réplicas ont continué à servir et le Service n'envoie du trafic qu'aux pods prêts. `kubectl rollout undo` a restauré la version précédente.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://crispy-guacamole-j69pxrqxq5j3jgww-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, à l'**API Server** (kube-apiserver) du control plane. Portainer tourne dans le cluster avec un ServiceAccount qui a les droits nécessaires. Le Deployment `mario` est un objet standard, visible avec `kubectl get deploy mario -o yaml`, identique à ceux créés en CLI (Portainer ajoute au plus ses propres labels/annotations).

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A (Ingress)** : l'Ingress `site` route le port 8081 via Traefik vers le Service `site` ; contrairement au port-forward, il survit à la suppression des pods.
    > **B (Probes et ressources)** : `readinessProbe` HTTP sur `/` et `requests`/`limits` (50m/100m CPU, 32Mi/64Mi mémoire). Avec une probe sur `/nope` (404), les nouveaux pods ne seraient jamais Ready : exclus des endpoints, rollout bloqué, anciens pods conservés.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
