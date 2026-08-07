# ADR 0001: Banco de Dados Fora do Cluster

- **Status:** Aprovado
- **Data:** 2026-08-06

## Contexto

A aplicação necessita de persistência de dados em um banco PostgreSQL. Era necessário definir se o banco de dados seria executado dentro do cluster Kubernetes ou como um serviço externo.

## Decisão

Foi adotado um banco de dados PostgreSQL externo ao cluster, acessado pela aplicação por meio da variável `DATABASE_URL`, armazenada no Secret `db-secret`.

## Consequências

### Positivas

- Redução da complexidade de administração do cluster.
- Separação entre a camada de aplicação e a camada de dados.
- Facilidade de backup, manutenção e atualização do banco de dados.

### Negativas

- Dependência de conectividade entre a aplicação e o banco de dados.
- Possível aumento de custos em comparação com uma instalação local no cluster.