# Sprint 28 — 5 oct 2026 → 16 oct 2026

> **Release 3 — Operación comercial y confianza del cliente** · **Duración:** 2 semanas · **Capacidad:** Normal  
> **Product Owner:** Milton Jovanni Rodríguez Silva · **Scrum Master:** Adrián Camaño Delgado · **Developers:** ambos

---

## 🎯 Objetivo del sprint

**Que la tienda venda bien desde el celular: revisada pantalla por pantalla con criterio de vendedor.**

## 📊 Resumen

| Indicador | Valor |
|---|---|
| Puntos comprometidos | 30 |
| Puntos completados (velocidad) | **21** |
| Cumplimiento del compromiso | 70 % |
| Arrastrado | MEJ-25, MEJ-26, TEC-18 |
| Puntos completados acumulados | 303 de 314 en el backlog |
| Puntos restantes del backlog | 11 |

> Los tres ítems arrastrados quedaron **programados y probados en local** dentro del sprint, pero no cumplían la Definition of Done porque se publicaron el 18-oct, junto con el resto del lote (ver [Sprint 29](Sprint-29)).

---

## 🗂️ Sprint Backlog

| ID | Ítem | Tipo | Pts | Responsable | Resultado |
|---|---|---|---|---|---|
| MEJ-18 | Pestaña del carrito solo donde el cliente compra + descripción con «Ver más» — arrastrado del Sprint 27 | Mejora | 2 | Adrián Camaño | ✅ Completado |
| MEJ-19 | Ficha del producto en celular y portátil: carrusel de fotos, barra fija de compra, compartir y «Precio a cotizar» | Mejora | 5 | Milton Rodríguez | ✅ Completado |
| MEJ-20 | Catálogo, inicio, pago y cuentas en celular + ronda «nada cortado» en todos los tamaños | Mejora | 3 | Adrián Camaño | ✅ Completado |
| MEJ-21 | Panel del administrador en celular e íconos en lugar de emojis | Mejora | 3 | Adrián Camaño | ✅ Completado |
| MEJ-22 | Métodos de pago reales: Transferencia (Nequi, Nu o Daviplata) y Efectivo | Mejora | 1 | Milton Rodríguez | ✅ Completado |
| MEJ-23 | Reordenar las fotos de un producto arrastrándolas o con flechas | Mejora | 2 | Milton Rodríguez | ✅ Completado |
| MEJ-24 | Renombrar un mobiliario conserva sus productos y sus materiales | Mejora | 3 | Milton Rodríguez | ✅ Completado |
| DOC-02 | Actualización de octubre de las historias de usuario y de la documentación de operación | Documentación | 2 | Adrián Camaño | ✅ Completado |
| MEJ-25 | Ficha sin saltos al abrir + abrir desde el carrito en el color elegido | Mejora | 3 | Milton Rodríguez | ↪️ Arrastrado al Sprint 29 (sin publicar) |
| MEJ-26 | Filtros del catálogo por mobiliario: primero el mueble, después material y precio | Mejora | 3 | Adrián Camaño | ↪️ Arrastrado al Sprint 29 (sin publicar) |
| TEC-18 | Correos sin costo a través del Gmail del negocio | Técnico | 3 | Milton Rodríguez | ↪️ Arrastrado al Sprint 29 (sin publicar) |

## 👥 Tareas y responsables

| Ítem | Tarea | Responsable |
|---|---|---|
| MEJ-18 | Publicación en el lote del 6-oct | Adrián Camaño |
| MEJ-19 | Implementación | Milton Rodríguez |
| MEJ-19 | Pruebas en 375 px, tablet, 1280×580 y 1280×620 (portátil y TV con escala del 150 %) | Adrián Camaño |
| MEJ-20 | Implementación y barrido con el detector automático de textos cortados | Adrián Camaño |
| MEJ-20 | Pruebas de regresión (invitado, cliente con cuenta) | Milton Rodríguez |
| MEJ-21 | Implementación (tablas → tarjetas, menú lateral, detalles de pedido) | Adrián Camaño |
| MEJ-21 | Revisión de las 16 pantallas del panel en 375, 768 y 1280×580 | Milton Rodríguez |
| MEJ-22 | Implementación | Milton Rodríguez |
| MEJ-22 | Validación con el negocio de los medios de pago aceptados | Adrián Camaño |
| MEJ-23 | Implementación | Milton Rodríguez |
| MEJ-23 | Pruebas en computador y pantalla táctil | Adrián Camaño |
| MEJ-24 | Implementación con bloqueo de concurrencia | Milton Rodríguez |
| MEJ-24 | Pruebas de renombrado con guardados simultáneos | Adrián Camaño |
| DOC-02 | Sección «Actualización — Octubre 2026» en 13 historias y guías de operación | Adrián Camaño |
| MEJ-25 | Implementación y registro de estados cada 10 ms en 8 tamaños de pantalla | Milton Rodríguez |
| MEJ-26 | Implementación | Adrián Camaño |
| TEC-18 | Diseño del envío por el Gmail del negocio | Milton Rodríguez |

---

## 🗣️ Daily Scrum — resumen del sprint

- Los créditos de Netlify se renovaron y el **6-oct** se publicó el lote completo (incluidos los dos cambios congelados del Sprint 27), aplicando la regla de publicar por lotes.
- El mismo día apareció un error grave: al renombrar un mobiliario («cama» → «camas») quedaba con 0 productos, porque los productos guardan el nombre y no el número de la categoría. Se corrigió en la misma jornada, con bloqueo para que un guardado simultáneo no deje productos huérfanos.
- La ficha se probó también en **1280×580 y 1280×620** (un portátil 1920×1080 o un televisor con escala de Windows al 150 %): ahí se escondían las medidas y el botón «Personalizar».
- El 12-oct se definió cómo enviar los correos sin pagar el servidor (con el Gmail del negocio). Esa parte, la ficha sin saltos y los filtros por mobiliario se dejaron listos en local para publicarlos en el siguiente lote.

## 🎬 Sprint Review

Se demostró la tienda en celular con criterio de vendedor: ficha con carrusel de fotos que se desliza con el dedo, barra fija con precio y «Comprar ahora», botón «Compartir», «Atrás» del celular que cierra la ficha sin perder el lugar en el catálogo, catálogo a 2 columnas, reseñas en carrusel, pago con resumen arriba, y el panel del administrador usable en el celular (tablas convertidas en tarjetas). También el pago con los dos medios que el negocio sí recibe, el orden de fotos por arrastre y el renombrado de mobiliario sin perder productos. MEJ-25, MEJ-26 y TEC-18 se mostraron en local, pero no se aceptan hasta publicarlos.

## 🔁 Retrospectiva

| ✅ Qué funcionó | ⚠️ Qué mejorar | 🎯 Acción acordada |
|---|---|---|
| Publicar por lotes: un solo despliegue grande en lugar de veinte pequeños. | Revisar solo en 1920 px escondía problemas que el cliente sí veía en portátiles con escala del 150 %. | Probar siempre en celular, tablet, **1280×580 / 1280×620** y computador antes de dar algo por terminado. |
| El detector automático de textos cortados encontró 20 problemas que a simple vista no se notaban. | Guardar el nombre de la categoría como texto hizo que un renombrado dejara productos sueltos. | Toda comparación de nombres de categoría pasa por una sola regla común, y todo campo nuevo que guarde ese nombre se actualiza al renombrar. |

## 🔎 Evidencia verificable

- 6-oct-2026 — Frontend `7e0c305` «Vista celular y vendedor: ficha con carrusel, barra de compra, catálogo a 2 columnas y nada cortado» (incluye los dos commits congelados del Sprint 27), `fb0afe1` «Panel: reordenar fotos arrastrando…» y `c920600` «Categorías: renombrar conserva sus productos…».
- 6-oct-2026 — Backend `b1092b9` «Editar producto: guardar el orden de las imágenes del color base» y `e9007de` «Renombrar un mobiliario ya no desconecta sus productos ni sus materiales».
- 11-oct-2026 — Historias HU-04, 05, 06, 07, 09, 11, 12, 13, 17, 18, 22, 25 y 26 con su sección «Actualización — Octubre 2026».
- 9 al 13-oct-2026 — Ficha sin saltos, filtros por mobiliario y diseño del correo gratuito, probados en local; publicados el 18-oct (ver Sprint 29).

---

| | |
|---|---|
| **Sprint anterior** | [← Sprint 27](Sprint-27) |
| **Sprint siguiente** | [Sprint 29 →](Sprint-29) |
| **Índices** | [16. Metodología Scrum](16.-Metodología-Scrum) · [17. Product Backlog](17.-Product-Backlog) · [18. Métricas](18.-Métricas-del-Proyecto) |
