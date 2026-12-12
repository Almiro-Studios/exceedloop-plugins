---
name: observe-ingestion
description: Send traces, logs and metrics from an app to ExceedLoop Observe over OpenTelemetry (OTLP/HTTP): endpoint, ingest token, environment variables and how to check that data arrives. Use when the user wants to add telemetry to a service.
---

# Observe: send telemetry

Observe takes OpenTelemetry over OTLP/HTTP.

- **Endpoints:** `https://observe.exceedloop.ai/v1/traces`, `/v1/logs` and `/v1/metrics`.
- **Auth:** an ingest token in the header `Authorization: Bearer <token>`. Create the token in the Observe settings for your project (scope `ingest:write`). Keep it in a secret store or an environment variable. Never commit it.

## Setup with the standard OpenTelemetry variables

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=https://observe.exceedloop.ai
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer ${OBSERVE_INGEST_TOKEN}"
OTEL_SERVICE_NAME=my-service
```

Use the OpenTelemetry SDK for the language of the app (Node, Python, Go, Java, .NET and others). Set the service name and, where the SDK allows it, the deployment environment, so services are easy to tell apart in Observe.

## Check that data arrives

1. Run the app and make a few requests.
2. Ask the agent to call `services_list`, or open Observe: the service should appear within a minute.
3. If nothing appears: check the token scope and project, that the endpoint has no trailing path on the base variable, and that the exporter protocol is `http/protobuf` or `http/json` (not gRPC).

Do not log secrets or personal data in span attributes or log bodies.
