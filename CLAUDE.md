# CLAUDE.md

Guia do Claude Code para este repositório (Avaliator — microsserviços Java/Spring Boot).

A fonte de verdade das regras para agentes de IA é `.github/generics-code-instructions.md`,
importada abaixo. Este arquivo só acrescenta o que é específico do Claude Code ou o que
aquele documento ainda não cobre.

@.github/generics-code-instructions.md

## Atualizações em relação ao documento acima

- Existem **três** serviços, não dois:
  - `catalogservice` (porta 8081) — produtos.
  - `feedbackservice` (porta 8882) — reviews; valida produto no catalog via OpenFeign e
    publica eventos Kafka (`review/application/ports/output/PublishReviewCreated`,
    adapter em `review/infrastruct/output/adapter/kafka/`).
  - `metricservice` — métricas de avaliação; consome eventos Kafka. Ainda não está no
    `compose-standalone.yaml` nem no Jenkinsfile.
- Stack: Java 21, Spring Boot 3.5.x, Spring Data JPA, Flyway (PostgreSQL, um schema por
  serviço), Spring Kafka (+ `spring-kafka-test`), OpenFeign, JUnit 5.
- Pacotes: `com.project.<service>.<bounded-context>.{domain,application,infrastruct,config}`.
  Note a grafia `infrastruct` (sem "ure") — mantenha-a.

## Comandos

Sempre execute a partir da pasta do serviço:

```bash
(cd <service> && ./mvnw clean package -DskipTests)   # build
(cd <service> && ./mvnw test)                        # todos os testes
(cd <service> && ./mvnw test -Dtest=CreateReviewUseCaseTest)            # uma classe
(cd <service> && ./mvnw test -Dtest=CreateReviewUseCaseTest#methodName) # um método
```

## Documentação de projeto

- `project-foundation/` — arquitetura, banco, dependências, infra, user stories e
  `development-plan.md` (status atual da implementação; atualize ao concluir etapas).
- `.github/prompts/` — instruções por tipo de tarefa (testes, arquitetura, infra, etc.).

## Fluxo de entrega com subagentes

Os papéis definidos em `.github/agents/` estão disponíveis como subagentes do Claude Code
em `.claude/agents/` (cada um carrega a definição original do `.github`). Ordem:

1. `business-logic-expert` — regras de negócio e user stories (não codifica).
2. `software-architect` — contratos, fronteiras, decisões (não codifica).
3. `software-development-engineer-in-test` — TDD, fase Red.
4. `software-development-engineer-in-coding` — fases Green e Refactor.

`dev-leader` atualiza o plano de desenvolvimento a partir das evidências do código.

## Regras

- Nunca leia, exiba ou commite `.env` (contém credenciais). Use `.env.example` como referência.
- Não rode `scripts/reset.sh`, `scripts/down.sh` ou comandos de cluster k8s sem confirmação.
