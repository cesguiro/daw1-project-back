---
name: k-presentation
description: Use when creating or changing the backend presentation layer, including REST controllers, request/response DTOs, and centralized exception handling.
---

# Backend presentation layer

- Name a controller for its resource using `ResourceController` and annotate it with `@RestController`.
- Name input DTOs `ResourceRequest` and output DTOs `ResourceResponse`, replacing `Resource` with the resource name. Use the appropriate request or response DTO rather than exposing persistence entities directly.
- For a resource represented in a list, use `ResourceSummaryResponse` for the summary DTO.
- Implement centralized exception handling with a class annotated with `@RestControllerAdvice`. Map exceptions to HTTP responses according to the existing API contract; do not invent an error response shape when one has not been specified.
- Keep class, method, variable, and constant names in English, use constructor injection, and follow the backend TDD guidelines in [AGENTS.md](../../../AGENTS.md).
