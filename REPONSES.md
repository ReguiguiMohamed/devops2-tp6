# TP6 — Réponses

**Nom Prénom :** Reguigui Mohamed

> Répondez sous chaque question, avec vos mots. Appuyez-vous sur ce que vous avez **observé** (valeurs, captures).

## Partie 0 — Mise en route

Le profil Minikube `tp6` utilise 2 processeurs et 4 500 Mo de mémoire. Avec cette configuration, le déploiement `front` utilise un seul réplica dans le namespace `cours`.

## Partie 1 — La stack de monitoring

**Q1.** Listez les pods du namespace `monitoring` et donnez le rôle de chacun en une ligne (qui expose des métriques, qui les collecte, qui les affiche).

- `monitoring-prometheus-node-exporter-7cfpq` expose les métriques du nœud Minikube, par exemple son CPU et sa mémoire.
- `monitoring-kube-state-metrics-ff7ff689b-pz7hl` expose l'état des objets Kubernetes, par exemple le nombre de réplicas disponibles.
- `prometheus-monitoring-kube-prometheus-prometheus-0` collecte les métriques auprès des cibles et les stocke sous forme de séries temporelles.
- `monitoring-grafana-5b9b4d8869-mrp2x` interroge Prometheus et affiche les résultats dans des tableaux de bord.
- `monitoring-kube-prometheus-operator-6b77dd6c5b-v8pwm` configure Prometheus à partir des ressources Kubernetes, comme les `ServiceMonitor`.
- `alertmanager-monitoring-kube-prometheus-alertmanager-0` regroupe les alertes envoyées par Prometheus et les achemine vers les destinataires configurés.

**Q2.** Pourquoi installer cette stack avec un chart Helm plutôt qu'avec des manifests écrits à la main, comme `k8s/` ? Qu'est-ce qu'une *release* ?

Le chart regroupe les manifests, les dépendances et les paramètres de la stack. Helm installe l'ensemble avec une seule commande et garde un historique des mises à jour. Une *release* est une installation du chart, avec son propre nom et ses propres valeurs. Ici, elle s'appelle `monitoring` et se trouve dans le namespace du même nom.

**Q3.** Combien de mémoire la stack de monitoring consomme-t-elle, comparée à l'application `cours` ? Indiquez comment vous l'avez mesuré (Grafana, ou `kubectl top pods -A` après `minikube addons enable metrics-server`).

Après avoir activé Metrics Server, j'ai lancé `kubectl --context tp6 top pods -A` et additionné les valeurs de la colonne mémoire dans chaque namespace. Au moment du relevé, les six pods de `monitoring` utilisaient **341 Mi**, contre **247 Mi** pour les trois pods de `cours` avec un seul réplica du front. L'écart était de **94 Mi**, soit environ **38 %** de plus pour le monitoring.

## Partie 2 — Prometheus et PromQL

**Q4.** Prometheus *va chercher* les métriques (modèle *pull*). Qu'est-ce qu'une cible (*target*) ? Que signifie une série `up` qui vaut `0` ?

Une cible est une adresse que Prometheus interroge régulièrement pour récupérer des métriques. `up = 0` signifie que la dernière collecte a échoué. Dans TP6, `node-exporter`, `kube-state-metrics` et les trois cibles du kubelet répondaient. Les cibles `kube-etcd`, `kube-scheduler` et `kube-controller-manager` étaient `DOWN`.

**Q5.** Pourquoi `container_cpu_usage_seconds_total` affichée seule est-elle peu lisible ? Que calcule `rate(...[2m])`, et quelle est son unité ici ?

Le compteur cumule le temps CPU depuis le démarrage du conteneur. Sa valeur dépend donc aussi de l'âge du conteneur. `rate(...[2m])` calcule son augmentation moyenne par seconde sur les deux dernières minutes. Le résultat est en secondes CPU par seconde, soit en cœurs. Une valeur de `0.25` correspond à un quart de cœur.

**Q6.** Parmi les requêtes b à e de la partie 2, lesquelles viennent de cAdvisor (via le kubelet), lesquelles de kube-state-metrics ? Quelle différence de nature entre les deux sources ?

Les requêtes **b** (mémoire) et **c** (CPU) viennent de cAdvisor, via le kubelet. Elles mesurent les ressources consommées par les conteneurs. Les requêtes **d** (redémarrages) et **e** (réplicas disponibles) viennent de kube-state-metrics, qui expose l'état des objets Kubernetes. Lors du relevé, Strapi avait redémarré une fois et le déploiement `front` avait un réplica disponible.

**Q7.** À quoi sert le filtre `container!=""` ? Retirez-le d'une requête : qu'est-ce qui change ?

Le filtre garde les séries qui portent un nom de conteneur. Avec le filtre, la requête mémoire affiche trois séries, une pour `front`, une pour `strapi` et une pour `postgres`. En le retirant, j'en ai obtenu neuf. Les six séries supplémentaires correspondent, pour chaque pod, au total du pod et à son conteneur d'infrastructure. Les inclure dans une somme par conteneur compterait une partie de la mémoire deux fois.

## Partie 3 — Grafana

**Q8.** D'où Grafana tire-t-il ses données (*Connections → Data sources*) ? Grafana stocke-t-il lui-même les métriques ?

La source de données configurée dans Grafana est Prometheus. Chaque panneau lui envoie une requête PromQL et affiche le résultat. Prometheus conserve l'historique des métriques. Grafana conserve la configuration des tableaux de bord.

**Q9.** Qu'apporte un dashboard Grafana par rapport à `kubectl get pods` ou `kubectl top pods` ?

`kubectl get pods` donne l'état actuel des pods et `kubectl top pods` donne un relevé récent de leur consommation. Dans Grafana, je peux suivre l'évolution du CPU et de la mémoire, comparer les pods sur la même période et retrouver le moment d'un pic. Le panneau `Pods prêts du front` affichait une ligne à **1**, ce qui correspond à l'unique réplica du front dans ce cluster.

Le tableau de bord du nœud indique environ **5,79 Gio** de mémoire totale. Avec le pilote Docker sous Windows, Node Exporter voit la mémoire de la machine virtuelle Docker Desktop. Les **4 500 Mo** configurés pour `tp6` limitent la mémoire du conteneur Minikube.

## Partie 4 — Observer

**Q10.** Pendant la charge, quels pods ont vu leur CPU monter ? Pourquoi Strapi aussi, alors que le script n'interroge que le front ?

Avec la requête CPU de la partie 2 (`rate` sur deux minutes), j'ai relevé après deux minutes de charge environ **0,64 cœur** pour le front, **0,28** pour Strapi et **0,07** pour PostgreSQL. Avant le test, ces valeurs étaient d'environ **0,004**, **0,012** et **0,005 cœur**. Chaque requête sur la page d'accueil amène le front à demander la liste des cours à Strapi. Strapi traite ces appels et lit les données dans PostgreSQL.

**Q11.** Les courbes réagissent avec un décalage. D'où vient-il (pensez à l'intervalle de collecte et à la fenêtre de `rate`) ?

Prometheus collecte les métriques toutes les 30 secondes. Il faut donc attendre le relevé suivant pour qu'un changement apparaisse. La requête CPU calcule ensuite un débit moyen sur deux minutes. Les échantillons d'avant le changement restent un moment dans cette fenêtre, ce qui rend la montée et la baisse progressives. Grafana actualise l'affichage toutes les 10 secondes.

**Q12.** Après `kubectl delete pod` sur un pod du front, pourquoi une **nouvelle** courbe est-elle apparue au lieu que l'ancienne continue ?

Le ReplicaSet a créé `front-64f979555c-xfg74` pour remplacer `front-64f979555c-pf7ws`. Le nom du pod fait partie des labels de la série. Prometheus enregistre donc les mesures du nouveau pod dans une nouvelle série. L'ancienne courbe reste visible dans l'historique jusqu'à son dernier relevé.

## Partie 5 — Synthèse

**Q13.** Ce TP observe l'infrastructure (CPU, mémoire, pods), pas le métier du site. Que faudrait-il ajouter pour voir le nombre de pages servies ou les erreurs 500 du front ? Et pour être **prévenu** automatiquement quand le front tombe à 0 pod ? (Citez les objets ou composants concernés.)

J'ajouterais au front un compteur de réponses HTTP, avec le code de statut comme label, et je l'exposerais sur `/metrics`. Un `ServiceMonitor` indiquerait à Prometheus de collecter cet endpoint via le Service du front. On pourrait alors afficher dans Grafana le nombre de pages servies sur une période et filtrer les réponses de statut `500`.

Pour détecter une panne, une `PrometheusRule` déclencherait une alerte lorsque `kube_deployment_status_replicas_available{namespace="cours", deployment="front"} == 0` pendant une minute. Prometheus évaluerait la règle et transmettrait l'alerte à Alertmanager, qui l'enverrait au destinataire configuré, par exemple par e-mail.
