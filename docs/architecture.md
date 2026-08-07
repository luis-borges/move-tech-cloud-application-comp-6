# Documentação de Arquitetura da Solução

**Aluno:** Luis Borges  
**Repositório do Projeto:** https://github.com/luis-borges/move-tech-cloud-application-comp-6

## 1. Inventário de Recursos

### Cluster Kubernetes (K3s)

| Recurso | Nome | Observação |
|---------|------|------------|
| Aplicação | Deployment `cloud-application` | API implantada no namespace `default` com 2 réplicas. |
| Exposição da Aplicação | Service `cloud-application` Type: LoadBalancer | Expõe a API na porta 80 através de um IP público. |
| Banco de Dados | PostgreSQL (DBaaS) | Banco de dados gerenciado, acessado externamente ao cluster através da variável `DATABASE_URL` armazenada no Secret `db-secret`. |
| Monitoramento | Prometheus | Responsável pela coleta de métricas da aplicação e do cluster. |
| Visualização | Grafana | Dashboard para visualização de métricas e observabilidade. |
| Alertas | Alertmanager | Gerenciamento de alertas do Prometheus. |
| Operador | Prometheus Operator | Gerencia os recursos da pilha de monitoramento. |
| Métricas do Cluster | kube-state-metrics | Expõe métricas dos objetos do Kubernetes. |
| Métricas dos Nós | Prometheus Node Exporter | Coleta métricas do nó Kubernetes. |
| Coleta de Métricas | ServiceMonitor `cloud-application` | Configura o Prometheus para coletar métricas da aplicação através do endpoint `/metrics`. |

---

## 2. Diagrama C2 (Nível de Contêineres)

```mermaid
graph TD
    USER[Usuário]
    LB["Service<br/>cloud-application<br/>(LoadBalancer)"]
    APP["cloud-application<br/>FastAPI"]
    DB[("PostgreSQL<br/>(DBaaS)")]
    PROM[Prometheus]
    GRAF[Grafana]

    USER -->|HTTP / HTTPS| LB
    LB -->|HTTP :80 → 8000| APP
    APP -->|TCP/TLS :5432| DB
    PROM -->|HTTP /metrics| APP
    GRAF -->|HTTP| PROM
```

---

## 3. Requisitos Não Funcionais (RNFs) e Estilo Arquitetural

**Estilo Arquitetural:** Monólito Modular em Camadas, implantado em contêineres Kubernetes.

| Requisito | Valor |
|-----------|-------|
| Disponibilidade (SLA) | 99,9% (meta) |
| Latência (P95) | < 500 ms (meta) |
| Vazão (RPS) | A definir após execução do teste de carga (k6). |
| Teto de Custo (FinOps) | A definir conforme os custos do ambiente implantado. |