---
name: k-presentation
description: Use when creating or changing the backend presentation layer, including REST controllers, request/response DTOs, and centralized exception handling.
---

# Backend presentation layer

- Name a controller for its resource using `ResourceController` and annotate it with `@RestController`.
- Name input DTOs `ResourceRequest` and output DTOs `ResourceResponse`, replacing `Resource` with the resource name. Use the appropriate request or response DTO rather than exposing persistence entities directly.
- For a resource represented in a list, use `ResourceSummaryResponse` for the summary DTO.
- Keep controllers as thin HTTP adapters: translate requests into calls to domain use cases and translate results into HTTP responses. Do not put business rules, calculations, filtering, pagination, persistence access, or other use-case decisions in controllers; delegate them to the responsible layer.
- Endpoints return `ResponseEntity` to express HTTP status, headers, and body explicitly. Do not expose domain models or persistence entities as HTTP responses.
- Do not add validation, restrictions, or behavior beyond the existing contract or explicit user request. HTTP format/structure validation may live in presentation when defined by the contract; business rules belong to the domain.
- Implement centralized exception handling with a class annotated with `@RestControllerAdvice`. Map exceptions to HTTP responses according to the existing API contract; do not invent an error response shape when one has not been specified.
- Translate domain exceptions centrally in the handler; do not duplicate exception-to-HTTP mapping in individual controllers.
- Keep class, method, variable, and constant names in English, use constructor injection, and follow the backend TDD guidelines in [AGENTS.md](../../../AGENTS.md).
