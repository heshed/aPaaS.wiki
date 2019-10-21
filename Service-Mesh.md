## Servie Mesh

개념 설명
- https://blog.envoyproxy.io/service-mesh-data-plane-vs-control-plane-2774e720f7fc

### data plane
네트워크 트래픽 flow 기능을 제공하는 sidecar proxy.
envoy, haproxy, nginx, linkerd, Traefik

- Service discovery
- Health checking
- Routing
- Load balancing
- Authentication & authorization
- Observability : statistics, logging, distributed tracing

### control plane
data plane 을 설정하고 관리하는 시스템
Istio Pilot, Nelson, SmartStack, [go-control-plane](https://github.com/envoyproxy/go-control-plane)

- The human...
- Control plane UI
- Workload scheduler
- Service discovery
- Sidecar proxy configuration APIs

### k8s 로컬 개발
- https://github.com/garden-io/garden
- https://github.com/kubernetes-sigs/kind

### ref

* https://cloud.google.com/istio/
* https://dzone.com/articles/istio-service-mesh-the-step-by-step-guide-part-2-t
* https://medium.com/@jwlee98/gcp-gke-%EC%B0%A8%EA%B7%BC-%EC%B0%A8%EA%B7%BC-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0-7%ED%83%84-istio-%EB%A1%9C-%ED%95%98%EB%8A%94-service-mesh-9e9363945cbb
