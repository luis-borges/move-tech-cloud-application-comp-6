# ADR 0003: Granularidade dos Serviços

- **Status:** Aprovado
- **Data:** 2026-08-06

## Contexto

Foi necessário definir se a aplicação seria dividida em múltiplos microsserviços ou mantida como um monólito modular durante o desenvolvimento desta solução.

## Decisão

Optou-se por manter a aplicação como um monólito modular, executado em um único contêiner Kubernetes. Essa abordagem reduz a complexidade da solução, facilita o desenvolvimento e atende aos requisitos atuais do projeto.

## Consequências

### Positivas

- Menor complexidade de desenvolvimento e implantação.
- Deploy único e gerenciamento simplificado.
- Facilidade de manutenção para aplicações de pequeno e médio porte.

### Negativas

- Escalabilidade apenas da aplicação como um todo.
- Caso o sistema cresça significativamente, poderá ser necessária uma futura divisão em microsserviços.