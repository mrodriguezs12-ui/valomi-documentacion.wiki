# Sprint 15 — 6 abr 2026 → 17 abr 2026

> **Release 1 — Construcción del producto** · **Duración:** 2 semanas · **Capacidad:** Normal  
> **Product Owner:** Milton Jovanni Rodríguez Silva · **Scrum Master:** Adrián Camaño Delgado · **Developers:** ambos

---

## 🎯 Objetivo del sprint

**Tener la base técnica funcionando y el acceso de usuarios.**

## 📊 Resumen

| Indicador | Valor |
|---|---|
| Puntos comprometidos | 19 |
| Puntos completados (velocidad) | **16** |
| Cumplimiento del compromiso | 84 % |
| Arrastrado | [HU-04](HU-04) |
| Puntos completados acumulados | 84 de 166 en el backlog |
| Puntos restantes del backlog | 82 |

---

## 🗂️ Sprint Backlog

| ID | Ítem | Tipo | Pts | Responsable | Resultado |
|---|---|---|---|---|---|
| TEC-01 | Repositorios, entornos y página de inicio | Técnico | 2 | Milton Rodríguez | ✅ Completado |
| TEC-02 | Entidades de datos y API REST base | Técnico | 5 | Adrián Camaño | ✅ Completado |
| TEC-03 | Autenticación con sesión firmada y roles | Técnico | 3 | Adrián Camaño | ✅ Completado |
| [HU-01](HU-01) | Registro de usuario | Historia de usuario | 2 | Milton Rodríguez | ✅ Completado |
| [HU-02](HU-02) | Inicio de sesión | Historia de usuario | 2 | Adrián Camaño | ✅ Completado |
| [HU-04](HU-04) | Explorar catálogo con filtros | Historia de usuario | 3 | Milton Rodríguez | ↪️ Arrastrado al [Sprint 16](Sprint-16) |
| [HU-05](HU-05) | Ver detalle de producto | Historia de usuario | 2 | Adrián Camaño | ✅ Completado |

## 👥 Tareas y responsables

| Ítem | Tarea | Responsable |
|---|---|---|
| TEC-01 | Implementación | Milton Rodríguez |
| TEC-01 | Pruebas de regresión | Adrián Camaño |
| TEC-02 | Implementación | Adrián Camaño |
| TEC-02 | Pruebas de regresión | Milton Rodríguez |
| TEC-03 | Implementación | Adrián Camaño |
| TEC-03 | Pruebas de regresión | Milton Rodríguez |
| HU-01 | Desarrollo de la historia (servidor y pantallas) | Milton Rodríguez |
| HU-01 | Revisión cruzada y pruebas de aceptación | Adrián Camaño |
| HU-01 | Documentación de la historia en formato de 10 secciones | Milton Rodríguez |
| HU-02 | Desarrollo de la historia (servidor y pantallas) | Adrián Camaño |
| HU-02 | Revisión cruzada y pruebas de aceptación | Milton Rodríguez |
| HU-02 | Documentación de la historia en formato de 10 secciones | Adrián Camaño |
| HU-04 | Desarrollo de la historia (servidor y pantallas) | Milton Rodríguez |
| HU-04 | Revisión cruzada y pruebas de aceptación | Adrián Camaño |
| HU-04 | Documentación de la historia en formato de 10 secciones | Milton Rodríguez |
| HU-05 | Desarrollo de la historia (servidor y pantallas) | Adrián Camaño |
| HU-05 | Revisión cruzada y pruebas de aceptación | Milton Rodríguez |
| HU-05 | Documentación de la historia en formato de 10 secciones | Adrián Camaño |

---

## 🗣️ Daily Scrum — resumen del sprint

Impedimento del 13 al 14 de abril: el catálogo y la ficha recibían los datos pero la pantalla no se actualizaba. La causa era el modo de detección de cambios de Angular; se corrigió y se convirtió en un patrón obligatorio del proyecto.

## 🎬 Sprint Review

Se demostró: registro, inicio de sesión con redirección por rol, página de inicio, catálogo con listado y ficha de producto. El catálogo quedó sin los filtros dinámicos y se arrastró.

## 🔁 Retrospectiva

| ✅ Qué funcionó | ⚠️ Qué mejorar | 🎯 Acción acordada |
|---|---|---|
| Se entregó software funcionando desde el primer sprint de construcción. | El error de actualización de pantalla consumió casi dos días. | Documentar el patrón de actualización en la guía del proyecto y aplicarlo en todo componente nuevo. |

## 🔎 Evidencia verificable

- 08-abr-2026 — «initial commit» (frontend) e «Inicio proyecto Quarkus» + «Configuración PostgreSQL» (backend).
- 13-abr-2026 — «Entidades JPA: 10 clases», «Backend completo: servicios y endpoints REST», «JWT implementado» y «Homepage Valomi».
- 14-abr-2026 — «fix: corregir change detection… catálogo y producto».
- 16-abr-2026 — «HU-01 registro» y «HU-02 login».
- 05 a 09-abr-2026 — ~120 ediciones en la wiki (historias y requerimientos).

---

| | |
|---|---|
| **Sprint anterior** | [← Sprint 14](Sprint-14) |
| **Sprint siguiente** | [Sprint 16 →](Sprint-16) |
| **Índices** | [16. Metodología Scrum](16.-Metodología-Scrum) · [17. Product Backlog](17.-Product-Backlog) · [18. Métricas](18.-Métricas-del-Proyecto) |
