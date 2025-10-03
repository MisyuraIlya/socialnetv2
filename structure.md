project-root/
├── services/                      # Microservices source code
│   └── users-service/             # Example microservice
│       ├── src/
│       ├── Dockerfile
│       ├── package.json (or pyproject.toml / composer.json etc.)
│       └── README.md
│
└── infra/                         # Infrastructure, deployments, configs
    ├── helm/                      # All Helm charts
    │   ├── environments/          # Stage-specific overrides
    │   │   ├── dev/
    │   │   │   ├── values.yaml
    │   │   │   └── secrets.yaml
    │   │   └── prod/
    │   │       ├── values.yaml
    │   │       └── secrets.yaml
    │   ├── observability/         # Monitoring, logging, tracing
    │   │   ├── prometheus.yaml
    │   │   ├── grafana.yaml
    │   │   ├── loki.yaml
    │   │   └── jaeger.yaml            
    │   │       
    │   ├── data/                  
    │   │   ├── postgres.yaml
    │   │   ├── redis.yaml
    │   │   ├── kafka.yaml
    │   │   └── minio.yaml
    │   └── services/              # Helm charts for microservices
    │       └── users.yaml
    │
    ├── k8s/                       # Raw K8s manifests (if needed)
    │   ├── namespaces/
    │   │   ├── dev.yaml
    │   │   └── prod.yaml
    │   ├── ingress.yaml