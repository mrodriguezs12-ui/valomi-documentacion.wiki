# Sprint 21 — 29 jun 2026 → 10 jul 2026

> **Release 2 — Producción, operación y mejora continua** · **Duración:** 2 semanas · **Capacidad:** Normal  
> **Product Owner:** Milton Jovanni Rodríguez Silva · **Scrum Master:** Adrián Camaño Delgado · **Developers:** ambos

---

## 🎯 Objetivo del sprint

**Estabilizar la tienda en producción.**

## 📊 Resumen

| Indicador | Valor |
|---|---|
| Puntos comprometidos | 10 |
| Puntos completados (velocidad) | **10** |
| Cumplimiento del compromiso | 100 % |
| Arrastrado | — |
| Puntos completados acumulados | 208 de 208 en el backlog |
| Puntos restantes del backlog | 0 |

---

## 🗂️ Sprint Backlog

| ID | Ítem | Tipo | Pts | Responsable | Resultado |
|---|---|---|---|---|---|
| TEC-10 | Estabilización en producción (imágenes en la nube, límites de carga, sesión vencida) | Técnico | 5 | Milton Rodríguez | ✅ Completado |
| TEC-11 | Búsqueda tolerante a tildes y errores de escritura | Técnico | 2 | Adrián Camaño | ✅ Completado |
| TEC-12 | Mejoras de uso del panel y de la ficha (recomendados, resumen de errores, orden de colores) | Técnico | 3 | Adrián Camaño | ✅ Completado |

## 👥 Tareas y responsables

| Ítem | Tarea | Responsable |
|---|---|---|
| TEC-10 | Implementación | Milton Rodríguez |
| TEC-10 | Pruebas de regresión | Adrián Camaño |
| TEC-11 | Implementación | Adrián Camaño |
| TEC-11 | Pruebas de regresión | Milton Rodríguez |
| TEC-12 | Implementación | Adrián Camaño |
| TEC-12 | Pruebas de regresión | Milton Rodríguez |

---

## 🗣️ Daily Scrum — resumen del sprint

Incidentes resueltos durante el sprint: fotos que se rompían al guardar un producto, error al eliminar imágenes, límite de tamaño al editar productos con muchas variantes, sesión vencida que dejaba el botón en «Guardando…» y colores que abrían en un orden distinto al del panel.

## 🎬 Sprint Review

Se demostró la estabilidad del panel con productos reales, el carrusel de recomendados con flechas y la búsqueda que tolera tildes y errores de escritura.

## 🔁 Retrospectiva

| ✅ Qué funcionó | ⚠️ Qué mejorar | 🎯 Acción acordada |
|---|---|---|
| Los incidentes se atendieron el mismo día en que el negocio los reportó. | Varios errores eran de configuración y se habrían detectado con un entorno de pruebas igual al de producción. | Probar las cargas de imágenes grandes antes de cada publicación. |

## 🔎 Evidencia verificable

- 27-jun-2026 — Integración de Cloudinary para imágenes persistentes.
- 28-jun-2026 — «Fix crítico: URLs de Cloudinary se rompían al guardar producto», «Fix 500 al eliminar imágenes», límite de carga a 100M y manejo de sesión vencida.
- 30-jun-2026 — Carrusel de recomendados con flechas.
- 04-jul-2026 — Orden de variantes, límite de campos de formulario, resumen de errores y «Guardar posiciones».
- 07-jul-2026 — «feat(buscador): búsqueda inteligente (acentos + mayúsculas + errores de dedo)».

---

| | |
|---|---|
| **Sprint anterior** | [← Sprint 20](Sprint-20) |
| **Sprint siguiente** | [Sprint 22 →](Sprint-22) |
| **Índices** | [16. Metodología Scrum](16.-Metodología-Scrum) · [17. Product Backlog](17.-Product-Backlog) · [18. Métricas](18.-Métricas-del-Proyecto) |
