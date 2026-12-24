# Serviço de Pagamentos Resiliente
[![CI](https://github.com/jansenguedes/pagamento-service-resiliente/actions/workflows/ci.yml/badge.svg)](https://github.com/jansenguedes/pagamento-service-resiliente/actions/workflows/ci.yml)

[🇬🇧 English](README.md)

Microsserviço de pagamentos de alta resiliência construído com **Java 17, Spring Boot 3.3 e Resilience4j**, projetado para continuar processando pagamentos mesmo quando o adquirente externo falha.

Este projeto foi o Projeto Aplicado da minha pós-graduação em Arquitetura de Software e Soluções com IA, inspirado na operação real de pagamentos do iFood Pago: instabilidade do adquirente não é exceção, é o caso normal que um sistema de pagamentos precisa sobreviver.

## Padrões de resiliência

| Padrão | Configuração |
|---|---|
| **Circuit Breaker** | Janela deslizante de 5 chamadas, abre com 50% de falhas, 10s em estado aberto, 3 chamadas permitidas em half-open |
| **Bulkhead** | Máximo de 10 chamadas simultâneas ao adquirente, sem fila de espera — isola falhas e protege as threads do serviço |
| **Retry + Fallback** | Nova tentativa automática em falhas transitórias, resposta de fallback quando o adquirente está indisponível |

Falhas registradas: `TimeoutException`, HTTP 5xx do adquirente e exceção de domínio (`AdquirenteIndisponivelException`).

## Observabilidade

![Dashboard de observabilidade — métricas reais de teste de carga local de 75s (2.664 pagamentos, 0 erros)](docs/grafana-dashboard.png)

Construído por quem trabalha com monitoramento todo dia — o serviço expõe:

- **Métricas Prometheus** via Spring Boot Actuator + Micrometer (`/actuator/prometheus`)
- **Saúde do circuit breaker** em `/actuator/health` e estado em `/actuator/circuitbreakers`
- **Histogramas de latência com buckets de SLO** (50ms–2s) em `http.server.requests`
- **Grafana + Prometheus** via Docker Compose, coleta a cada 5s

## API

```http
POST /api/pagamentos
Content-Type: application/json

{
  "valor": 150.00,
  "moeda": "BRL"
}
```

## Rodando localmente

Requisitos: Java 17+, Maven, Docker (para Prometheus/Grafana).

```bash
# Subir o serviço
mvn spring-boot:run

# Subir a stack de observabilidade (Prometheus :9090, Grafana :3000)
docker compose up -d
```

## Testes

Testes unitários com JUnit 5 cobrindo o comportamento de resiliência do serviço, incluindo cenários de falha estilo chaos contra o adquirente (6/6 cenários aprovados).

```bash
mvn test
```

## Arquitetura

Diagramas no modelo C4 neste repositório:
- [Diagrama de Contexto do Sistema](Diagrama%20de%20Contexto%20do%20Sistema%20(System%20Context).md)
- [Diagrama de Contêineres](Diagrama%20de%20Cont%C3%AAineres%20(Container%20Diagram).md)

## Stack

Java 17 · Spring Boot 3.3 · Resilience4j 2.1 · Spring Boot Actuator · Micrometer · Prometheus · Grafana · Docker Compose · JUnit 5

## Autor

**Jansen Barbosa** — Analista de Sistemas (SRE/Operações) no iFood, trabalhando com Datadog, Grafana, Kubernetes e resposta a incidentes em sistemas de pagamento. Pós-graduação em Arquitetura de Software e Soluções com IA (XPE).

[LinkedIn](https://www.linkedin.com/in/jansenbarbosa) · [GitHub](https://github.com/jansenguedes)
