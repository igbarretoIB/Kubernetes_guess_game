# Arquitetura da aplicação

## Arquitetura Kubernetes do Guess Game

O diagrama a seguir representa a instalação Kubernetes com k3d e o chart
Helm. A documentação MkDocs é servida separadamente em um container NGINX.

```mermaid
flowchart TB
    USER["Usuário no navegador"]
    OP["Operador: Helm e kubectl"]
    PF["kubectl port-forward<br/>localhost:8080"]
    DOCS["Documentação MkDocs<br/>localhost:8081"]

    subgraph CLUSTER["Cluster k3d / k3s: server e agent"]
        API["API e controladores Kubernetes"]
        DNS["CoreDNS"]
        METRICS["Metrics Server"]
        STORAGE["Provisionador local-path"]

        subgraph NS["Namespace guessgame"]
            FS["Service frontend<br/>ClusterIP :80"]
            FD["Deployment frontend"]
            FP["Pod frontend<br/>React + NGINX"]
            CM["ConfigMap NGINX"]
            BS["Service backend<br/>ClusterIP :5000"]
            BD["Deployment backend"]
            BP["Pods backend<br/>Flask: 1 a 3 réplicas"]
            HPA["HPA backend<br/>CPU alvo 50%"]
            DS["Service database<br/>ClusterIP :5432"]
            DD["Deployment database"]
            DP["Pod PostgreSQL"]
            SECRET["Secret do banco"]
            PVC["PVC: 1 Gi"]
        end
        PV["Volume persistente local"]
    end

    USER --> PF --> FS
    USER --> DOCS
    OP -->|"instala e consulta"| API
    API -.-> FD
    API -.-> BD
    API -.-> DD
    FD -->|"gerencia"| FP
    FS -->|"seleciona"| FP
    CM -.->|"configura"| FP
    FP -->|"/create, /guess/, /health"| BS
    BS -->|"seleciona"| BP
    BD -->|"gerencia"| BP
    METRICS -->|"métricas de CPU"| HPA
    HPA -->|"ajusta réplicas"| BD
    BP -->|"SQL"| DS
    DS -->|"seleciona"| DP
    DD -->|"gerencia"| DP
    SECRET -.->|"credenciais"| BP
    SECRET -.->|"credenciais"| DP
    DP -->|"monta"| PVC
    PVC -->|"vincula"| PV
    STORAGE -.->|"provisiona"| PV
    FP -.->|"resolve Services"| DNS
    BP -.->|"resolve Services"| DNS
```

- O navegador acessa o frontend via port-forward; os Services `ClusterIP`
  encaminham o tráfego dentro do cluster, sem exigir Ingress.
- O NGINX encaminha as rotas da API ao backend; o backend acessa o PostgreSQL.
- O HPA usa métricas do Metrics Server para ajustar o Deployment do backend.
- O PVC vincula o armazenamento do PostgreSQL a um volume provisionado pelo
  `local-path`, na configuração padrão do k3s usada no laboratório.
- Os Pods podem ser agendados no server ou no agent; o diagrama não indica
  uma distribuição fixa nem alta disponibilidade entre máquinas.
- O container MkDocs não faz parte do chart Kubernetes.

O [guia Kubernetes](../kubernetes/kubernetes.md) explica os componentes e a
instalação; [Construção e testes](../kubernetes/construcao-testes.md) registra
os comandos e as evidências observadas.
