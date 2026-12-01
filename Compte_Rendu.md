## Partie 1 :

1. On vérifie que minikube est installé avec 'minikube version' :
![minikube version](./screenshot/minikube_version.png)

2. On démarre minikube avec la commande suivante :
![minikube start](./screenshot/minikube_start.png)

3. On vérifie le status de minikube avec la commande suivante :
![minikube status](./screenshot/minikube_status.png)

4. On vérifie la version de kubernetes utilisée avec minikube grâce à la commande suivante :
![kubectl version](./screenshot/kubectl_version.png)

## Partie 2 :
1. La commande suivante permet de vérifier les noeuds du cluster de minikube : 
![minikube nodes](./screenshot/kubectl_get_po_A.png)

2. La commande suivante permet d'afficher les informations du noeud principal :
![node description](./screenshot/kubectl_describe_nodes.png)

3. Pour lister tous les namespaces on utilise la commande suicante :
![get namespaces](./screenshot/kubectl_get_namespaces.png)

4. le namespace utilisé par défaut est "default"

## Partie 3 :
1. Voici le fichier yaml qui permet de créer le pod :
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec: 
  containers:
    - name: nginx-container
      image: nginx:1.21.6
      ports:
      - containerPort: 80

```
2. On applique le fichier deployment comme ceci :
![get namespaces](./screenshot/P3_1_nginx_pod_create_apply.png)

3. Puis on peut vérifier avec la commande kubectl get pods : 

![get namespaces](./screenshot/kubectl_get_nginx_pod.png)

4. On peut voir que le pod est en Running.

5. On peut afficher les logs de ce pod: 
![get namespaces](./screenshot/kuebctl_logs_nginx_pod.png)

## Partie 4 :
1. Le fichier suivant permet de déployer 3 pods : 
``` yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-pod
  labels:
    app: nginx

spec: 
  replicas: 2
  
  selector: 
    matchLabels:
      app: nginx
  
  template:
    metadata: 
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx-container
          image: nginx:1.21.6
          ports:
          - containerPort: 80
```

2. et 3.  On applique ce fichier (2 pods sont attendus) : 
![get nginx pod](./screenshot/p4_1_nginx_pod_create_apply.png)

4. On modifie le nombre de réplicas :
``` yaml
...
spec: 
  replicas: 2
...
```
5. Puis on réapplique et on vérifie que le changement est bien pris en compte :

![get nginx pod](./screenshot/p4_1_nginx_pod_create_apply_2.png)

## Partie 5 :
1. On crée le service avec le fichier suivant : 

```yaml
apiVersion: v1
kind : Service
metadata:
  name: service-nginx
spec:
  selector: 
    app: nginx
  type: NodePort
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

2. Le service utilisé est un service de type NodePort.

3. Il faut appliquer le manifest avant de vérifier que le service est bien mis en place :

![get nginx pod](./screenshot/p5_1_service_NodePort_create_apply.png)

4. Pour rendre l'application disponible il faut utiliser un port forward via la commande suivante : 
![get nginx pod](./screenshot/Port_forward.png)

5. Ce qui permet de valider l'accès web à l'application : 

![get nginx pod](./screenshot/acces_web.png)


## Partie 6 :
2. On voit dans le screenshot du describe : 
![get nginx pod](./screenshot/kubectl_describe_nginx_pod.png)

L'ip du node sur lequel le pod est créé (192.168.49.2), l'IP interne du Pod (10.244.0.4), sont état (Running), les labels associés au pod, le port ouvert sur le pod (80 pour http avec nginx) et l'image (nginx:1.21.6).

3. Dans le screenshot des événements du déploiement du pod on peut voir :

![get nginx pod](./screenshot/kubectl_describe_pod_events.png)

L'attribution du pod au seul noeud minikube du scheduler, le kubelet qui va voir que l'image nginx:1.21.6 est déjà présente sur l'hôte et va l'attribuer au conteneur, puis le kubelet va créer et démarrer le conteneur.

4. Comme on peut le voir sur le screenshot ci dessous :

![get nginx pod](./screenshot/kuebectl_delete_pod_scale.png)

Le pod est présent avant la suppression, puis après la suppression, on peut voir qu'un nouveau pod à été créé automatiquement (celui qui date de 3s). C'est dû au replicaset qui recréé le pod pour matcher le paramètre replica.

## Partie 7 :

1. et 2. On supprime le deployment et le service comme ceci :

![get nginx pod](./screenshot/kubectl_delete_deployment_service.png)

3. On peut vérifier qu'aucune ressource n'est disponible avec la commande suivante : 
![get nginx pod](./screenshot/kubectl_get_all.png)

4. Et minikube s'arrête avec la commande suivante :
![get nginx pod](./screenshot/minikube_stop.png)

## Questions de réflexion :

1. Un pod seul n'est pas managé, alors qu'avec un deployment il est managé et n'est pas perdu/supprimé, en cas de suppression ou d'erreur du pod par exemple. Le deployment permet d'y ajouter une couche replicas qui autoscale le pod.

2. Le service gère la partie routing relatifs aux pods. Ils servent souvent à exposer les applications mis en place sur les pods.

3. Minikube est léger : Il ne déploie qu'un seul noeud et ne consomme pas beaucoup, comparé aux conteneurs kubernetes classiques qui ont besoin de 3 noeuds pour fonctionner ce qui prends plus de ressources.

4. Si un pod se met en panne dans un Deployment, le pod sera supprimé et recré pour matcher la valeur de replicas du fichier deployment.
