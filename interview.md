"Istio is a service mesh that manages service-to-service communication in Kubernetes.
It provides traffic management, security, observability and policy enforcement. 
The control plane is mainly handled by istiod, which manages configuration, service discovery, traffic policies and security-related configuration. 
The data plane consists of Envoy proxies that handle actual application traffic. 
I use VirtualServices for routing and traffic splitting, and DestinationRules for subsets and traffic policies such as load balancing, connection pools and outlier detection.
Istio also provides mTLS for secure service-to-service communication and integrates with tools such as Prometheus, Grafana, Kiali and Jaeger for observability."


# 1. Check Istio installation
istioctl version

# 2. Enable sidecar injection
kubectl label namespace dev istio-injection=enabled

# 3. Deploy your application
kubectl apply -f payment.yaml -n dev

# 4. Check the Pod
kubectl get pods -n dev

# 5. Check containers
kubectl get pod <pod-name> -n dev \
-o jsonpath='{.spec.containers[*].name}'

# 6. Check Envoy logs
kubectl logs <pod-name> \
-c istio-proxy -n dev

# 7. Check proxy synchronization
istioctl proxy-status
