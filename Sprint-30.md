# Sprint 30 — 2 nov 2026 → 13 nov 2026 *(en curso)*

> **Release 3 — Operación comercial y confianza del cliente** · **Duración:** 2 semanas · **Capacidad:** Normal  
> **Product Owner:** Milton Jovanni Rodríguez Silva · **Scrum Master:** Adrián Camaño Delgado · **Developers:** ambos

---

## 🎯 Objetivo del sprint

**Terminar lo que da confianza al comprar (envío claro, avisos al negocio, términos y garantía) y dejar evidencia de que cada historia funciona.**

## 📊 Resumen *(al 4-nov-2026)*

| Indicador | Valor |
|---|---|
| Puntos comprometidos | 30 (23 arrastrados del Sprint 29 + MEJ-43 + DOC-04) |
| Puntos completados hasta hoy | **6** |
| Puntos por hacer en el sprint | 24 |
| Puntos completados acumulados | 343 de 369 en el backlog |
| Puntos restantes del backlog | 26 (los 24 del sprint + MEJ-14) |

---

## 🗂️ Sprint Backlog

| ID | Ítem | Hallazgo | Tipo | Pts | Responsable | Resultado |
|---|---|---|---|---|---|---|
| MEJ-32 | Correo al negocio por cada pedido, personalizado, refacción y cancelación del cliente — arrastrado | #9 | Mejora | 2 | Milton Rodríguez | ✅ Completado (publicado 4-nov) |
| MEJ-33 | Ciudad obligatoria al pagar + «Envío no incluido» en ficha, carrito, pago, confirmación y correo — arrastrado | #10 | Mejora | 2 | Adrián Camaño | ✅ Completado (publicado 4-nov) |
| MEJ-43 | Precio opcional al editar un producto (sin precio = «Precio a cotizar») + aviso de pago destacado en dorado | Urgente del Product Owner | Mejora | 2 | Milton Rodríguez | ✅ Completado (publicado 4-nov) |
| MEJ-34 | Página «Términos, envíos y garantía» (Ley 1480) — arrastrado | #11 | Mejora | 3 | Milton Rodríguez | ⏳ Por hacer — espera los datos del negocio |
| MEJ-35 | Instrucciones después de comprar + «Confirmar pedido» + correo al pasar a «enviado» — arrastrado | #12 | Mejora | 3 | Adrián Camaño | ⏳ Por hacer |
| MEJ-36 | Carrito del invitado con precios al día — arrastrado | #14 | Mejora | 2 | Adrián Camaño | ⏳ Por hacer |
| MEJ-37 | Evitar pedidos duplicados cuando el servidor tarda — arrastrado | #15 | Mejora | 3 | Milton Rodríguez | ⏳ Por hacer |
| MEJ-38 | Filtro de presupuesto máximo o rango doble — arrastrado | #17 | Mejora | 2 | Adrián Camaño | ⏳ Por hacer — el Product Owner elige la opción |
| MEJ-39 | Rastreo de refacciones de invitado — arrastrado | #18 | Mejora | 2 | Milton Rodríguez | ⏳ Por hacer |
| MEJ-40 | Imagen al compartir y dirección canónica por página — arrastrado | #19 | Mejora | 1 | Adrián Camaño | ⏳ Por hacer |
| MEJ-41 | Círculos de color con nombres compuestos — arrastrado | #20 | Mejora | 1 | Adrián Camaño | ⏳ Por hacer |
| MEJ-42 | Detalles visuales menores — arrastrado | #21 | Mejora | 2 | Milton Rodríguez | ⏳ Por hacer |
| DOC-04 | Evidencias de funcionamiento por historia (capturas en computador y celular) + documento Word completo del proyecto | Pedido del Product Owner | Documentación | 5 | Ambos | ⏸️ En pausa por decisión del Product Owner (4-nov) |

## 👥 Tareas y responsables

| Ítem | Tarea | Responsable |
|---|---|---|
| MEJ-32 · MEJ-33 · MEJ-43 | Explicar cada cambio al Product Owner e implementar tras su aprobación | según la tabla |
| MEJ-32 · MEJ-33 · MEJ-43 | Pruebas en local: invitado, cliente con cuenta y panel del administrador (con una cuenta de prueba temporal), correos con un servidor simulado, en celular, tablet, portátil con escala del 150 % y computador | el otro integrante |
| MEJ-32 · MEJ-33 · MEJ-43 | Publicación (primero el servidor, después la tienda) y verificación en el sitio real | Milton Rodríguez |
| DOC-04 | Piloto con el Módulo 01 (HU-01, 02, 03, 30, 31) antes de los otros 7 módulos | Ambos |

---

## 🗣️ Daily Scrum — resumen del sprint *(se completa durante el sprint)*

- **4-nov:** el Product Owner aprobó MEJ-33. Se comprobó que no hacía falta cambiar la base de datos: todo pedido, incluido Personalizar, se confirma en la página de pago. Pidió revisar a fondo la ciudad: en rojo con su mensaje y sin avanzar hasta escribirla. Se probó con un cliente con cuenta (la ciudad sale del perfil) y en el panel.
- **4-nov:** el Product Owner reportó que el panel exigía «precio mayor que cero» y chocaba con «si no tiene precio, se cotiza por WhatsApp». Se hizo MEJ-43 (sin texto de ayuda, a pedido suyo) junto con el aviso de pago destacado. DOC-04 queda en pausa.
- **4-nov:** publicados backend `a02c525` y frontend `c637de2` (este lote incluye MEJ-32, MEJ-33 y MEJ-43). Para subir la tienda, el Product Owner inició sesión en GitHub desde su computador.
- **Impedimento:** MEJ-34 sigue esperando los datos de garantía, tiempos y anticipo.

## 🎬 Sprint Review *(13-nov-2026)*

Pendiente. Ya aceptado en producción el 4-nov:
- ciudad obligatoria (en rojo con su mensaje si falta);
- aviso «Envío no incluido» en la ficha, el carrito, el pago, la confirmación y el correo;
- correo al negocio por cada pedido, personalizado, refacción y cancelación;
- precio opcional al editar un producto;
- aviso «Sin cobros en línea» destacado en dorado.

## 🔁 Retrospectiva *(13-nov-2026)*

Pendiente.

## 🔎 Evidencia verificable

- 4-nov-2026 — Backend `a02c525` «Correo al negocio por cada pedido, ciudad obligatoria y precio opcional al editar producto»; frontend `c637de2` «Ciudad obligatoria y aviso de envío, aviso de pago destacado y precio opcional».
- 4-nov-2026 — Verificado en producción: el servidor rechaza un pedido sin ciudad (`CIUDAD_OBLIGATORIA`); la tienda publicada (`main-4J2CEYBL.js`) muestra la ciudad en rojo con su mensaje sin enviar el pedido, el aviso dorado animado y «Envío no incluido» en la ficha y el carrito; el mensaje «El precio debe ser mayor que cero» ya no existe en el código publicado.

---

| | |
|---|---|
| **Sprint anterior** | [← Sprint 29](Sprint-29) |
| **Sprint siguiente** | [18. Métricas del Proyecto →](18.-Métricas-del-Proyecto) |
| **Índices** | [16. Metodología Scrum](16.-Metodología-Scrum) · [17. Product Backlog](17.-Product-Backlog) · [18. Métricas](18.-Métricas-del-Proyecto) |
