# Sprint 31 — 16 nov 2026 → 27 nov 2026 *(en curso)*

> **Release 3 — Operación comercial y confianza del cliente** · **Duración:** 2 semanas · **Capacidad:** Normal  
> **Product Owner:** Milton Jovanni Rodríguez Silva · **Scrum Master:** Adrián Camaño Delgado · **Developers:** ambos

---

## 🎯 Objetivo del sprint

**Darle al negocio el control de lo que vende y lo que cobra (Registro con abonos), cerrar los pendientes de la revisión del 17-oct y presentar el proyecto en la universidad.**

## 📊 Resumen *(al 24-nov-2026)*

| Indicador | Valor |
|---|---|
| Puntos comprometidos | 28 (16 arrastrados del Sprint 30 + DOC-05, MEJ-46 y DOC-06) |
| Puntos completados hasta hoy | **11** |
| Puntos por hacer en el sprint | 17 |
| Puntos completados acumulados | 367 de 386 en el backlog |
| Puntos restantes del backlog | 19 (los 17 del sprint + MEJ-14) |

---

## 🗂️ Sprint Backlog

| ID | Ítem | Origen | Tipo | Pts | Responsable | Resultado |
|---|---|---|---|---|---|---|
| DOC-06 | Presentación del proyecto (Proyecto 4) con el contenido que pidió el profesor y diagramas UML reales | Entrega académica | Documentación | 3 | Milton Rodríguez | ✅ Completado (16-nov) |
| MEJ-46 | **Registro**: Reportes y Estadísticas en una sola página, abonos con fecha y hora, fecha de entrega y cálculos con la hora de Colombia | Pedido del Product Owner (20-nov) | Mejora | 8 | Milton Rodríguez | ✅ Completado (publicado 24-nov) |
| DOC-05 | Las 6 pruebas que requieren el correo real, el celular del equipo o el servicio que mantiene despierto el servidor (PR-02-11, PR-03-07, PR-03-08, PR-25-05, PR-30-11, PR-31-12) | Sale de DOC-04 (Sprint 30) | Documentación | 1 | Milton Rodríguez (Product Owner) | ⏳ Por hacer |
| MEJ-35 | Instrucciones después de comprar + «Confirmar pedido» + correo al pasar a «enviado» — arrastrado | #12 | Mejora | 3 | Adrián Camaño | ⏳ Por hacer |
| MEJ-36 | Carrito del invitado con precios al día — arrastrado | #14 | Mejora | 2 | Adrián Camaño | ⏳ Por hacer |
| MEJ-37 | Evitar pedidos duplicados cuando el servidor tarda — arrastrado | #15 | Mejora | 3 | Milton Rodríguez | ⏳ Por hacer |
| MEJ-38 | Filtro de presupuesto máximo o rango doble — arrastrado | #17 | Mejora | 2 | Adrián Camaño | ⏳ Por hacer — el Product Owner elige la opción |
| MEJ-39 | Rastreo de refacciones de invitado — arrastrado | #18 | Mejora | 2 | Milton Rodríguez | ⏳ Por hacer |
| MEJ-40 | Imagen al compartir y dirección canónica por página — arrastrado | #19 | Mejora | 1 | Adrián Camaño | ⏳ Por hacer |
| MEJ-41 | Círculos de color con nombres compuestos — arrastrado | #20 | Mejora | 1 | Adrián Camaño | ⏳ Por hacer |
| MEJ-42 | Detalles visuales menores — arrastrado | #21 | Mejora | 2 | Milton Rodríguez | ⏳ Por hacer |

## 👥 Tareas y responsables

| Ítem | Tarea | Responsable |
|---|---|---|
| MEJ-46 | Publicación (primero el servidor, que crea la columna de fecha de entrega y la tabla de abonos; después la tienda) y verificación en el sitio real | Milton Rodríguez |
| DOC-05 | Hacer las 6 pruebas con el correo y el celular del negocio y enviar las capturas para la wiki | Milton Rodríguez (Product Owner) |
| MEJ-35 a MEJ-42 | Explicar cada cambio al Product Owner e implementar tras su aprobación; pruebas en celular, tablet, portátil con escala del 150 % y computador | según la tabla |

---

## 🗣️ Daily Scrum — resumen del sprint *(se completa durante el sprint)*

- **16-nov:** se hizo la presentación del proyecto. Una primera versión con la plantilla del profesor quedó corta en contenido y en diseño; el Product Owner pidió usar el estilo de una presentación suya con el contenido de la plantilla. Quedó la versión 2 (23 diapositivas) con diagramas UML reales: clases a partir de las entidades, componentes con sus interfaces y despliegue con nodos y artefactos.
- **17-nov:** para la clase de arquitectura se armó una demostración aparte (FastAPI con los patrones Command y CQRS, y documentación Swagger) sobre una copia de la base de datos, sin tocar la tienda. El menú lateral de esta wiki se reorganizó: secciones numeradas, historias agrupadas por módulo y sprints agrupados por fase.
- **19-nov:** depuración del proyecto con aprobación del Product Owner: se enviaron a la Papelera las versiones viejas de la presentación, archivos temporales y carpetas de compilación. Las dos compilaciones siguen funcionando.
- **20-nov:** a pedido del Product Owner, **Registro** (MEJ-46): Reportes y Estadísticas se unen en una sola página con periodo (Este mes, 3 y 6 meses, todo), tarjetas conectadas a los estados (Pedidos nuevos, En preparación, Entregados, Por cobrar / Cobrado), ventas de pedidos y de refacciones por fecha de entrega, más vendidos y lista por estado. Nuevos: **abonos** con fecha y hora en pedidos y refacciones, **fecha de entrega**, cálculos con la hora de Colombia, y el primer estado se llama «Recibido» para el cliente y «Pedido nuevo» en el panel. 14 pruebas nuevas (PR-20-12 a PR-20-25), dos de ellas baterías automáticas con 168 comprobaciones (servidor, panel y cliente) que encontraron y corrigieron D-32 a D-35; por decisión del Product Owner los abonos de lo cancelado no cuentan en «Cobrado»; HU-20 actualizada y notas en HU-13, 15, 21 y 28. Sin publicar.
- **23-nov:** cierre formal del Sprint 30 en la wiki (Review, Retrospectiva, backlog y métricas).
- **24-nov:** el Product Owner pidió publicar. Antes se repitieron las baterías del Registro en local: 173 comprobaciones correctas (85 del servidor, 63 del panel y 25 del cliente, incluida una compra completa de invitada). Dos guiones de prueba se corrigieron (buscaban un botón con otras mayúsculas y un cliente con un número fijo); la tienda no tenía fallas. Publicados backend `a22cb23` y frontend `57ee13e`. El Product Owner propuso códigos de descuento para sus transmisiones en TikTok; se le presentó una propuesta para aprobar.

## 🎬 Sprint Review *(27-nov-2026)*

Pendiente.

## 🔁 Retrospectiva *(27-nov-2026)*

Pendiente.

## 🔎 Evidencia verificable

- 16-nov-2026 — `docs/Presentacion-Proyecto4-Muebles-Valomi-v2.pptx` (23 diapositivas).
- 17-nov-2026 — Wiki `2361b83` «Menú lateral reorganizado: secciones numeradas, historias por módulo y sprints por fase».
- 24-nov-2026 — Backend `a22cb23` «Registro: abonos, fecha de entrega y hora de Colombia»; frontend `57ee13e` (bundle `main-7MR5NR4E.js`). Verificado en el sitio real: catálogo, ficha, rastreo y pago sin errores, panel protegido y candado del proxy activo.
- 20-nov-2026 — Wiki `f019087`, `dd91d86` y `0c5ed16`: Registro con abonos y fecha de entrega, HU-20 con 14 pruebas nuevas y las fallas D-32 a D-35 corregidas.

---

| | |
|---|---|
| **Sprint anterior** | [← Sprint 30](Sprint-30) |
| **Sprint siguiente** | [18. Métricas del Proyecto →](18.-Métricas-del-Proyecto) |
| **Índices** | [16. Metodología Scrum](16.-Metodología-Scrum) · [17. Product Backlog](17.-Product-Backlog) · [18. Métricas](18.-Métricas-del-Proyecto) |
