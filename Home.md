**Descrizione**

![](https://github.com/Rickyc81/appunti-di-kubernetes/blob/main/assets/kubernetes-cluster-architecture.svg)

Kubernetes è un sistema open source che ha come compito principale l'orchestrazione di container, in maniera automatizzata, per eseguire deployments, scalare, e gestire applicazioni containerizzate.

Il sistema è composto essenzialmente da un nodo master e n nodi worker, il o il nodo master è il cervello del sistema, che coordina l'orchestrazione dei container, questo comprende i seguenti componenti.

## _Control Plane Node/Master Node_
A lui fanno riferimento tutti i nodi per coordinarsi nell'esecuzione dei containers e coordina i processi centrali atti al funzionamento del cluster. Spesso viene replicato su piu server in modo da garantire alta disponibilità.

## _Componenti del Control Plane_

### kube-apiserver
E' il componente principale di kubernetes, include una interfaccia API REST e il suo scopo è l'autenticazione, la validazione delle richieste, modifica del db ETCD, fa da tramite tra l'utente e il cluster per la sua gestione.

### kube-controller-manager
E' un processo critico in kubernetes, esso si occupa di mantenere lo stato del cluster.
Tra le sue responsabilità rientrano il monitoring del cluster attraverso l'api-server, tiene traccia della configurazione corrente dei pods, dei deployments, services...
Confrontando lo stato del server con il desiderato tramite il manifest identifica eventuali discrepanze e se una discrepanza viene trovata attiva i controller appropriati per far ritornare il cluster allo stato desiderato. (Replication Controller, Endpoints Controller, Namespace Controller, Node Controller, Token Controller, Lease Controller, Service Account Controller)

### kube-scheduler
Il Kube Scheduler è un processo che assegna i pods ai nodi, determina quale dei nodi è piu favorevole ad alloggiare un determinato pod in base ai constraints e alle risorse disponibili sul nodo.

### etcd
E' uno store/database "Chiave-Valore" che immagazzina i dati proveniente dall'Api Server

### cloud-controller-manager

## _Componenti del Nodo Worker_
