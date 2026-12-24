# Resilient Payment Service
[![CI](https://github.com/jansenguedes/pagamento-service-resiliente/actions/workflows/ci.yml/badge.svg)](https://github.com/jansenguedes/pagamento-service-resiliente/actions/workflows/ci.yml)

[🇧🇷 Português](README.pt-BR.md)

A high-resilience payment microservice built with **Java 17, Spring Boot 3.3 and Resilience4j**, designed to keep processing payments even when the external payment acquirer fails.

This project was built as the applied project of my postgraduate degree in Software Architecture and AI Solutions, inspired by real payment operations at iFood Pago: acquirer instability is not an exception, it is the normal case a payment system must survive.

## Resilience patterns

| Pattern | Configuration |
|---|---|
| **Circuit Breaker** | Count-based sliding window of 5 calls, opens at 50% failure rate, 10s wait in open state, 3 permitted calls in half-open |
| **Bulkhead** | Max 10 concurrent calls to the acquirer, no waiting queue — isolates failures and protects the service threads |
| **Retry + Fallback** | Automatic retry on transient failures, graceful fallback response when the acquirer is unavailable |

Recorded failures: `TimeoutException`, HTTP 5xx from the acquirer, and a domain exception (`AdquirenteIndisponivelException`).

## Observability

![Observability dashboard — real metrics from a 75s local load test (2,664 payments, 0 errors)](docs/grafana-dashboard.png)

Built by someone who works with monitoring every day — the service exposes:

- **Prometheus metrics** via Spring Boot Actuator + Micrometer (`/actuator/prometheus`)
- **Circuit breaker health** in `/actuator/health` and state in `/actuator/circuitbreakers`
- **Latency histograms with SLO buckets** (50ms–2s) on `http.server.requests`
- **Grafana + Prometheus** stack via Docker Compose, scraping every 5s

## API

```http
POST /api/pagamentos
Content-Type: application/json

{
  "valor": 150.00,
  "moeda": "BRL"
}
```

## Running locally

Requirements: Java 17+, Maven, Docker (for Prometheus/Grafana).

```bash
# Start the service
mvn spring-boot:run

# Start observability stack (Prometheus :9090, Grafana :3000)
docker compose up -d
```

## Tests

Unit tests with JUnit 5 covering the payment service resilience behavior, including chaos-style failure scenarios against the acquirer (6/6 scenarios passing).

```bash
mvn test
```

## Architecture

C4 model diagrams are in this repository:
- [System Context Diagram](Diagrama%20de%20Contexto%20do%20Sistema%20(System%20Context).md)
- [Container Diagram](Diagrama%20de%20Cont%C3%AAineres%20(Container%20Diagram).md)

## Stack

Java 17 · Spring Boot 3.3 · Resilience4j 2.1 · Spring Boot Actuator · Micrometer · Prometheus · Grafana · Docker Compose · JUnit 5

## Author

**Jansen Barbosa** — System Analyst (SRE/Operations) at iFood, working with Datadog, Grafana, Kubernetes and incident response on payment systems. Postgraduate degree in Software Architecture and AI Solutions (XPE).

[LinkedIn](https://www.linkedin.com/in/jansenbarbosa) · [GitHub](https://github.com/jansenguedes)
