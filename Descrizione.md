**Descrizione**

Kubernetes è un sistema open source che ha come compito principale l'orchestrazione di container, in maniera automatizzata, per eseguire deployments, scalare, e gestire applicazioni containerizzate.

Il sistema è composto essenzialmente da un nodo master e n nodi worker, il o il nodo master è il cervello del sistema, che coordina l'orchestrazione dei container, questo comprende i seguenti componenti.

## _Control Plane Node/Master Node_
A lui fanno riferimento tutti i nodi per coordinarsi nell'esecuzione dei containers e coordina i processi centrali atti al funzionamento del cluster. Spesso viene replicato su piu server in modo da garantire alta disponibilità.

## _Componenti del Control Plane_

### kube-apiserver

### kube-controller-manager

### kube-scheduler

### etcd