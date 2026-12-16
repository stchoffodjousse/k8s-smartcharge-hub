- ClusterIP by defaut : this mean that service are exposed inside the cluster
- NodePort: this mean that service are exposed on a one port of the node
- LoadBalancer: require load balancer
- ExternalName: associate a service name with a DNS

how to access service inside a cluster ?
<service-name>.<namespace>.svc.cluster.local