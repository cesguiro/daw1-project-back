---
name: k-domain
description: Convenciones de la capa de dominio del backend y sus modelos. Usar al crear, modificar o revisar modelos y reglas de dominio.
---

# Capa de dominio

- La capa de dominio vive bajo el paquete `domain`.
- Los modelos de dominio se ubican en `domain.model` y representan conceptos y reglas del dominio; no los mezcles con controladores, DTOs ni detalles de persistencia.
- Los contratos de servicio del dominio se ubican en `domain.service` como interfaces. Sus implementaciones se ubican en `domain.service.impl`.
- Los servicios reciben los datos necesarios para ejecutar el caso de uso y coordinan sus reglas y operaciones; el controlador no debe asumir lógica propia del caso de uso, como cálculos, filtrados o paginación.
- Expresa los errores del dominio mediante excepciones apropiadas, lanzadas desde el servicio o la regla que detecta el fallo. No uses `Optional` como sustituto de una excepción cuando la ausencia representa un error del caso de uso; reserva resultados opcionales para ausencias que formen parte legítima del resultado.
- No añadas reglas ni validaciones de negocio que no estén definidas por el contrato o solicitadas explícitamente.
- Si se acuerda una implementación fake/mock temporal, colócala en la implementación del servicio de dominio (por ejemplo, `BookServiceImpl`), no en el controlador ni en DTOs. Mantén claro que es una fuente temporal y no una integración de persistencia.
- Cuando la petición afecte a un servicio de dominio y aún no exista un contrato o implementación necesarios, aplica el flujo de aviso y confirmación de `.opencode/agents/do-code.md` antes de ampliar el alcance.
- Usa nombres de clases, métodos, variables y constantes en inglés, y sigue las instrucciones de `AGENTS.md`.
