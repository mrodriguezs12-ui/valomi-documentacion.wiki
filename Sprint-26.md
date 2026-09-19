# Sprint 26 — 7 sep 2026 → 18 sep 2026

> **Release 2 — Producción, operación y mejora continua** · **Duración:** 2 semanas · **Capacidad:** Normal — cierre de entrega  
> **Product Owner:** Milton Jovanni Rodríguez Silva · **Scrum Master:** Adrián Camaño Delgado · **Developers:** ambos

---

## 🎯 Objetivo del sprint

**Comprar en 4 clics y elevar la seguridad de la tienda.**

## 📊 Resumen

| Indicador | Valor |
|---|---|
| Puntos comprometidos | 29 |
| Puntos completados (velocidad) | **27** |
| Cumplimiento del compromiso | 93 % |
| Arrastrado | MEJ-13 |
| Puntos completados acumulados | 263 de 267 en el backlog |
| Puntos restantes del backlog | 4 |

---

## 🗂️ Sprint Backlog

| ID | Ítem | Tipo | Pts | Responsable | Resultado |
|---|---|---|---|---|---|
| MEJ-03 | Círculos de color reales en catálogo y ficha | Mejora | 3 | Adrián Camaño | ✅ Completado |
| MEJ-04 | Ficha de producto en ventana sobre el catálogo + correo obligatorio | Mejora | 3 | Milton Rodríguez | ✅ Completado |
| MEJ-05 | Pago en una pantalla y datos recordados (UX1–UX5, UX7) | Mejora | 5 | Milton Rodríguez | ✅ Completado |
| MEJ-06 | Validación de correo en el servidor (S5) | Mejora | 1 | Adrián Camaño | ✅ Completado |
| MEJ-07 | Cierre de accesos a datos ajenos (S7) | Mejora | 2 | Adrián Camaño | ✅ Completado |
| MEJ-08 | Límite de subida de imágenes por visitante (S6) | Mejora | 1 | Adrián Camaño | ✅ Completado |
| MEJ-09 | Rastreo en un clic desde el correo (UX9) | Mejora | 1 | Adrián Camaño | ✅ Completado |
| MEJ-10 | Buscador global en el menú (UX6) | Mejora | 3 | Milton Rodríguez | ✅ Completado |
| MEJ-11 | Sesión en cookie segura (S1) | Mejora | 5 | Milton Rodríguez | ✅ Completado |
| MEJ-12 | Verificación en dos pasos para administradores (S3) | Mejora | 3 | Adrián Camaño | ✅ Completado |
| MEJ-13 | Rotación de la llave de firma de sesiones (S2) | Mejora | 2 | Milton Rodríguez | ↪️ Arrastrado al siguiente incremento |

## 👥 Tareas y responsables

| Ítem | Tarea | Responsable |
|---|---|---|
| MEJ-03 | Implementación | Adrián Camaño |
| MEJ-03 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Milton Rodríguez |
| MEJ-04 | Implementación | Milton Rodríguez |
| MEJ-04 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Adrián Camaño |
| MEJ-05 | Implementación | Milton Rodríguez |
| MEJ-05 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Adrián Camaño |
| MEJ-06 | Implementación | Adrián Camaño |
| MEJ-06 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Milton Rodríguez |
| MEJ-07 | Implementación | Adrián Camaño |
| MEJ-07 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Milton Rodríguez |
| MEJ-08 | Implementación | Adrián Camaño |
| MEJ-08 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Milton Rodríguez |
| MEJ-09 | Implementación | Adrián Camaño |
| MEJ-09 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Milton Rodríguez |
| MEJ-10 | Implementación | Milton Rodríguez |
| MEJ-10 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Adrián Camaño |
| MEJ-11 | Implementación | Milton Rodríguez |
| MEJ-11 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Adrián Camaño |
| MEJ-12 | Implementación | Adrián Camaño |
| MEJ-12 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Milton Rodríguez |
| MEJ-13 | Implementación | Milton Rodríguez |
| MEJ-13 | Pruebas de regresión (invitado, cliente con cuenta, administrador) | Adrián Camaño |

---

## 🗣️ Daily Scrum — resumen del sprint

Se trabajó con una lista de verificación de regresión (invitado, cliente con cuenta, personalizado, refacción, administrador) después de cada cambio de seguridad. La rotación de la llave quedó lista, pero requiere un paso del dueño en el servidor de producción.

## 🎬 Sprint Review

Se demostró la compra en 4 clics con datos recordados, la ficha en ventana sobre el catálogo, los círculos de color, el buscador global (Ctrl+K), la sesión en cookie segura, la verificación en dos pasos para administradores, el cierre de accesos a datos ajenos, el límite de subida de imágenes y el rastreo en un clic desde el correo. La rotación de la llave pasa al siguiente incremento.

## 🔁 Retrospectiva

| ✅ Qué funcionó | ⚠️ Qué mejorar | 🎯 Acción acordada |
|---|---|---|
| Mejoras grandes de seguridad sin romper ningún flujo existente. | La rotación de la llave depende de una acción fuera del equipo. | Documentar el paso a paso en la guía de publicación y coordinar la ventana de cambio con el negocio. |

## 🔎 Evidencia verificable

- 10-sep-2026 — «Círculos de color en el catálogo + selector visual de hasta 3 hex en el admin».
- 18-sep-2026 — «Modal de producto en catálogo», «Checkout en una pantalla + datos recordados», «S5», «S7», «S6», «UX9», «S1», «UX6» y «S3».
- 18-sep-2026 — Rama «s2-rotar-llaves» con la rotación de la llave (pendiente de integrar).

---

| | |
|---|---|
| **Sprint anterior** | [← Sprint 25](Sprint-25) |
| **Sprint siguiente** | [18. Métricas del Proyecto →](18.-Métricas-del-Proyecto) |
| **Índices** | [16. Metodología Scrum](16.-Metodología-Scrum) · [17. Product Backlog](17.-Product-Backlog) · [18. Métricas](18.-Métricas-del-Proyecto) |
