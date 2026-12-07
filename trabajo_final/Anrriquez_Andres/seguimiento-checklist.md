# Informe de seguimiento del Trabajo Final

- **Alumno:** Aldo Andrés Anrriquez
- **Comisión:** Noche — Seminario de Aplicación Profesional / Trabajo Final de Ingeniería (sede Rosario)
- **Documento de esta entrega:** [LOREBEL - Trabajo Final.pdf](LOREBEL%20-%20Trabajo%20Final.pdf) (también en Word)
- **Última actualización:** 05/12/2026
- **Solución tecnológica:** Lorebel, sistema web de gestión para talleres de reparación (Laravel 12, PHP 8.2, MySQL). Repositorio: https://github.com/Andres8920/Lorebel-Sistema-De-Reparaciones
- **Iteración documentada en la parte técnica:** iteración 2, cobro de órdenes como requerimiento CORE (CU-10).

Las ubicaciones se dan por sección. La numeración de figuras es correlativa en todo el documento.

## Plan de negocio (puntos 1 a 9)

| Punto | Ubicación | Observación |
|---|---|---|
| Resumen ejecutivo | Antes de la parte B | — |
| 1. Descripción general | Secciones 1.1 a 1.12 | Misión, visión y propósito en recuadros (1.5). |
| 2. Análisis estratégico | Secciones 2.1 y 2.2 | PEST, competencia, cadena de valor, FCE y Porter. |
| 3. Análisis FODA | Sección 3 | Matriz FODA en dos tablas. |
| 4. Segmentación | Sección 4 | — |
| 5. Plan de acción | Sección 5 | — |
| 6. Plan de marketing | Sección 6 | Incluye 6.8 Marketing sustentable (video en el README). |
| 7. Operaciones | Sección 7 | — |
| 8. Plan económico-financiero | Sección 8 | VAN, TIR, payback y punto de equilibrio en 8.9; escenarios en 8.10. |
| 9. Factibilidades | Sección 9 | Técnica, comercial, administrativa y legal. |

## Requerimientos

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Funcionales identificados y numerados | Sección 12.1 — RF-10 y reglas RN01 a RN10 |
| ✅ Cumple | No funcionales clasificados | Sección 12.1 — RNF-01 a RNF-06 con criterio de aceptación |
| ✅ Cumple | Alcance y actores acordados | Secciones «Alcance de la iteración 2» y 12.1 (actores) |
| ✅ Cumple | Glosario | Sección «Glosario», antes de la bibliografía |
| ✅ Cumple | Requisito vinculado con casos de uso | Secciones 12.1 y 12.3 — RF-10 ↔ CU-10 a CU-21 |
| ✅ Cumple | Criterio de aceptación por requisito | Sección 12.1 — «Criterios de aceptación del requerimiento CORE» |

## Casos de uso y especificaciones

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Diagrama general con actores, casos y límite del sistema | Sección 12.3.1 |
| ✅ Cumple | include y extend usados con sentido | Sección 12.3.1 — CU-11 y CU-21 incluidos; CU-12 y CU-13 como extensiones |
| ✅ Cumple | Especificación del caso relevante | Sección 12.3.2 — CU-10 completo; 12.3.3, casos relacionados resumidos |
| ✅ Cumple | Curso básico en voz activa | Sección 12.3.2 — «Flujo principal» |
| ✅ Cumple | Alternativos, excepciones y reglas | Sección 12.3.2 — A1 a A4 y E1 a E5; reglas RN01 a RN10 en 12.1 |
| ⚠️ Falta | Hito RRR revisado con interesados | Falta registrar fecha y quién revisó. Pendiente. |

## Modelo de dominio

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Clases del lenguaje del negocio | Sección 12.3.4 — modelo conceptual |
| ✅ Cumple | Atributos, relaciones y multiplicidades | Sección 12.4.2 — modelo actualizado |
| ✅ Cumple | Modelo actualizado después de robustez | Sección 12.4.2 |

## Prototipo / guion de interfaz

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Pantallas y estados relevantes | Sección 12.2 — cobro, cuotas, transferencia, Mercado Pago, MODO, seña y regla RN09 |
| ✅ Cumple | Pantallas vinculadas con casos | Sección 12.2 y flujos de 12.3.2 |
| ⚠️ Falta | Prototipo revisado con usuarios | No hay registro de revisión con el taller piloto. Pendiente. |

## Arquitectura

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Capas, componentes y responsabilidades | Anexo 14.4 — figura y tabla de capas |
| ✅ Cumple | Vista de datos | Sección 12.6.2 — diagrama de entidad-relación y diccionario de la tabla pagos |
| ✅ Cumple | Decisiones justificadas | Anexo 14.4 — patrones y decisiones de seguridad de la integración de pagos |
| ✅ Cumple | Calidad y testing considerados | Anexo 14.5 |

## Diagramas de robustez

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Diagrama del caso de uso diseñado | Sección 12.4.1 — CU-10 |
| ✅ Cumple | Boundary, Control y Entity diferenciados | Sección 12.4.1 |
| ⚠️ Falta | Hito PDR aprobado | Pendiente de registrar. |

## Diagramas de secuencia

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Diagrama por caso de uso | Sección 12.5.1 — cobro con Mercado Pago y notificación asíncrona; Anexo 14.3 — auditoría |
| ✅ Cumple | Participantes derivados de robustez y arquitectura | Sección 12.5.1 — vista, controlador, Form Request, servicio, modelos, fábrica, estrategia y API |

## Diagrama de clases

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Clases con atributos y operaciones | Sección 12.5.2 — vistas (a) y (b) |
| ✅ Cumple | Tipos, visibilidad y firmas | Sección 12.5.2 — firmas tomadas del código de la iteración 2 |
| ✅ Cumple | Relaciones y multiplicidades | Sección 12.5.2 — composición Reparacion–Pago, asociaciones con Cliente, Tecnico y User |
| ✅ Cumple | Interfaces que aíslan lo que puede cambiar | Sección 12.5.2 — interfaz PasarelaPago (Strategy) |
| ✅ Cumple | Consistencia con secuencias y código | Secciones 12.5.1, 12.5.2 y 12.6.1 |
| ⚠️ Falta | Hito CDR aprobado | Pendiente de registrar. |

## Patrones de diseño

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Cada patrón resuelve un problema concreto | Anexo 14.4 — Strategy, Factory, Service Layer, Value Object, Observer |
| ✅ Cumple | Clases reflejan el patrón | Sección 12.5.2 |
| ✅ Cumple | Alternativas, beneficios y costos | Anexo 14.4 — tabla «Alternativas consideradas, beneficios y costos de cada patrón» |

## Testing estructural

| Estado | Criterio | Ubicación en el documento |
|---|---|---|
| ✅ Cumple | Unidad y grafo de flujo | Anexo 14.5.1 — `PagoService::validarPago()` |
| ✅ Cumple | Complejidad ciclomática y caminos | Anexo 14.5.1 — V(G) = 8 por los tres métodos; caminos C1 a C8 |
| ✅ Cumple | Casos normales, límites y fallas | Anexo 14.5.2 — partición de equivalencia y valores límite |
| ✅ Cumple | Pruebas re-ejecutables | `php artisan test` en GitHub Actions (PHP 8.4) — 32 pruebas, 91 aserciones, todas aprobadas |
| ✅ Cumple | Cobertura medida y evidencia adjunta | Anexo 14.5.1, «Cobertura medida» — PagoService 88,8 %, total 52,3 %; `evidencia/resultado-pruebas-2026-12-07.txt` |

## Anexos exigidos por la guía

| Anexo | Ubicación |
|---|---|
| Auditoría | Anexo 14.3 |
| Métricas (Puntos de Casos de Uso) | Anexo 14.2 |
| Reportes | Sección 13 |
| Instructivo | Sección 15 |

## Entrega por GitHub

- **Carpeta:** `trabajo_final/Anrriquez_Andres/`
- **Actualización:** abrir un nuevo pull request con el título `Entrega TP — Anrriquez Andrés`, como pide `trabajo_final/README.md`.
