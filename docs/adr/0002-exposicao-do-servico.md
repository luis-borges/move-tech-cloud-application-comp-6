# ADR 0002: Exposição do Serviço

- **Status:** Aprovado
- **Data:** 2026-08-06

## Contexto

A API precisava ser disponibilizada para acesso externo, permitindo que clientes consumissem os endpoints da aplicação implantada no cluster Kubernetes.

## Decisão

Foi utilizado um Service do tipo `LoadBalancer` para expor a aplicação, disponibilizando um endereço IP público para acesso aos serviços da API.

## Consequências

### Positivas

- Publicação simples da aplicação para acesso externo.
- Integração nativa com a infraestrutura Kubernetes.
- Facilidade para utilização por clientes e ferramentas de teste.

### Negativas

- Dependência de um balanceador de carga externo.
- Maior exposição da aplicação, exigindo cuidados adicionais de segurança.