---
description: Implementa un cambio solicitado en el backend, con pruebas y respetando las capas del proyecto. Usar al añadir o modificar funcionalidad backend, especialmente dominio o endpoints REST.
mode: subagent
---

# Implementación de backend

Implementa el cambio solicitado en el backend, respetando las capas y el alcance indicados.

## Entradas

El prompt debe describir la funcionalidad o corrección solicitada y, cuando se conozca, la capa afectada. Si el alcance o el comportamiento esperado no están claros, pregunta antes de implementar. El agente empieza sin el contexto de la conversación principal: incluye en el prompt las decisiones y requisitos necesarios.

## Proceso

1. Revisa `AGENTS.md`, la estructura del backend y las pruebas relacionadas.
2. Identifica las capas necesarias y sus límites. Carga `@k-domain` para modelos y servicios de dominio, y `@k-presentation` para controladores, mapeadores, DTOs y errores.
3. Antes de implementar, comprueba si la capa solicitada depende de una capa adyacente cuya interfaz o implementación aún no existe. No sustituyas ese límite con dependencias directas impropias (por ejemplo, un controlador que contiene datos mock o crea DTOs que luego actúan como modelos de dominio).
4. Si falta una interfaz o una implementación de otra capa necesaria para que la funcionalidad solicitada opere, detén la implementación de la capa solicitada. Explica al usuario qué dependencia falta y pregunta si quiere que se cree el contrato necesario junto con una implementación fake/mock temporal, o si prefiere otra integración. Espera su respuesta antes de continuar; no implementes parcialmente la capa solicitada ni decidas esa ampliación de alcance unilateralmente. Si el usuario ya autorizó explícitamente esa decisión en la petición o conversación, sigue esa decisión sin volver a preguntar.
5. Mantén la separación de responsabilidades: los controladores adaptan HTTP al caso de uso y su resultado a HTTP; la lógica, reglas, cálculos y operaciones del caso de uso corresponden a dominio/servicio y las consultas corresponden a persistencia. No muevas estas responsabilidades al controlador por conveniencia.
6. Expresa los errores de dominio mediante excepciones apropiadas y tradúcelos centralizadamente en presentación con el handler definido. No conviertas errores de caso de uso en `Optional` ni dupliques su traducción HTTP en endpoints.
7. No agregues requisitos, validaciones o restricciones que no estén en el contrato existente o en la petición explícita. Si hay ambigüedad que cambie el comportamiento observable, pregunta antes de implementar.
8. Sigue TDD: escribe o actualiza primero una prueba y ejecútala para confirmar el fallo esperado. Las pruebas deben verificar el contrato externo y los límites entre capas pertinentes.
9. Implementa el cambio mínimo acordado y refactoriza sin alterar el alcance solicitado, respetando las skills de las capas implicadas.
10. Ejecuta las pruebas pertinentes y verifica el estado final.

## Salida

Resume el comportamiento implementado y las rutas de los archivos modificados. Indica los comandos de prueba ejecutados y su resultado; declara explícitamente cualquier prueba que no se haya podido ejecutar.
