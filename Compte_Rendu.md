## Partie 2 :

4. le namespace utilisé par défaut est "default"

## Partie 5 :
2. Le service utilisé est un service de type NodePort.

## Partie 6 :
2. On voit dans le screenshot du describe : 

L'ip du node sur lequel le pod est créé (192.168.49.2), l'IP interne du Pod (10.244.0.4), sont état (Running), les labels associés au pod, le port ouvert sur le pod (80 pour http avec nginx) et l'image (nginx:1.21.6).

3. Dans le screenshot des événements du déploiement du pod on peut voir :

L'attribution du pod au seul noeud minikube du scheduler, le kubelet qui va voir que l'image nginx:1.21.6 est déjà présente sur l'hôte et va l'attribuer au conteneur, puis le kubelet va créer et démarrer le conteneur.

4. Comme on peut le voir sur le screenshot ci dessous :

Le pod est présent avant la suppression, puis après la suppression, on peut voir qu'un nouveau pod à été créé automatiquement (celui qui date de 3s). C'est dû au replicaset qui recréé le pod pour matcher le paramètre replica.

## Questions de réflexion :

1. Un pod seul n'est pas managé, alors qu'avec un deployment il est managé et n'est pas perdu/supprimé, en cas de suppression ou d'erreur du pod par exemple. Le deployment permet d'y ajouter une couche replicas qui autoscale le pod.

2. Le service gère la partie routing relatifs aux pods. Ils servent souvent à exposer les applications mis en place sur les pods.

3. Minikube est léger : Il ne déploie qu'un seul noeud et ne consomme pas beaucoup, comparé aux conteneurs kubernetes classiques qui ont besoin de 3 noeuds pour fonctionner ce qui prends plus de ressources.

4. Si un pod se met en panne dans un Deployment, le pod sera supprimé et recré pour matcher la valeur de replicas du fichier deployment.

