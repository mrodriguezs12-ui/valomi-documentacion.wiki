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
| MEJ-34 | Página «Términos, envíos y garantía» (Ley 1480) — arrastrado | #11 | Mejora | 3 | Milton Rodríguez | 🔧 Hecho en local, falta publicar |
| MEJ-35 | Instrucciones después de comprar + «Confirmar pedido» + correo al pasar a «enviado» — arrastrado | #12 | Mejora | 3 | Adrián Camaño | ⏳ Por hacer |
| MEJ-36 | Carrito del invitado con precios al día — arrastrado | #14 | Mejora | 2 | Adrián Camaño | ⏳ Por hacer |
| MEJ-37 | Evitar pedidos duplicados cuando el servidor tarda — arrastrado | #15 | Mejora | 3 | Milton Rodríguez | ⏳ Por hacer |
| MEJ-38 | Filtro de presupuesto máximo o rango doble — arrastrado | #17 | Mejora | 2 | Adrián Camaño | ⏳ Por hacer — el Product Owner elige la opción |
| MEJ-39 | Rastreo de refacciones de invitado — arrastrado | #18 | Mejora | 2 | Milton Rodríguez | ⏳ Por hacer |
| MEJ-40 | Imagen al compartir y dirección canónica por página — arrastrado | #19 | Mejora | 1 | Adrián Camaño | ⏳ Por hacer |
| MEJ-41 | Círculos de color con nombres compuestos — arrastrado | #20 | Mejora | 1 | Adrián Camaño | ⏳ Por hacer |
| MEJ-42 | Detalles visuales menores — arrastrado | #21 | Mejora | 2 | Milton Rodríguez | ⏳ Por hacer |
| DOC-04 | Evidencias de funcionamiento por historia (capturas en computador y celular) + documento Word completo del proyecto | Pedido del Product Owner | Documentación | 5 | Ambos | 🔧 En curso — los 8 módulos probados (338 pruebas), Word APA 7 generado; faltan 6 pruebas del equipo |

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
- **4-nov:** el Product Owner entregó los datos del negocio (abono del 50 %, entrega en Bogotá de 1 a 15 días hábiles, revisión en la entrega, garantía de 1 año y de 6 meses en refacciones) y se hizo MEJ-34 en local. Propuso una ruleta de descuento en el envío: se hará como sorpresa en la entrega, sin anunciarla en la web, mientras confirma con Coljuegos si necesita permiso.
- **4-nov:** se decidió mudar el sitio a un servidor propio (VPS) cuando termine el desarrollo.
- **5-nov:** el Product Owner reactivó DOC-04 con el nombre «Pruebas». Se probó el Módulo 01 completo (HU-01, 02, 03, 30 y 31): 47 pruebas cumplidas con capturas en computador y celular, y 5 pendientes que requieren un correo real o el celular del equipo. Las pruebas encontraron 4 defectos reales en las páginas de acceso (registro que se quedaba cargando con un correo repetido, indicador de fortaleza que decía «Fuerte» con una contraseña débil, chulos dorados que no se veían y un mensaje de error frío); se corrigieron y se volvieron a probar. Se agregó la página «19. Plan de Pruebas», el marco legal y ambiental en «05», las preguntas orientadoras en «02», y se generó el documento Word completo con normas APA 7.
- **5 y 6-nov:** se publicó en la wiki la documentación del Módulo 01 (GitHub rechazaba los archivos con «contrasena» en el nombre; se renombraron con «clave» y se subieron por partes). Se probó el Módulo 02 (HU-04 a HU-08 y HU-29): 48 pruebas cumplidas y 1 pendiente por falta de datos, usando datos temporales que luego se borraron. Aparecieron 3 defectos más (D-05: flecha del precio en el primer cambio de color; D-06: ficha vacía mientras carga; D-07: flecha invisible con «reducir movimiento»), corregidos y probados de nuevo.
- **6-nov:** se probó el Módulo 03 (HU-09 a HU-12, HU-27 y HU-28): 65 pruebas cumplidas, con compras de una invitada ficticia y de la cuenta de prueba, correos leídos en un buzón simulado y pruebas de errores (falla del servidor, producto retirado, cantidades imposibles). Aparecieron 5 defectos (D-08: indicación del celular cortada; D-09: descripción vacía sin marcar en rojo; D-10: aviso incompleto al faltar ciudad y método de pago; D-11: centavos en el correo y la notificación del precio; D-12: una foto de refacción que no subía se perdía sin avisar), corregidos y probados de nuevo.
- **6-nov:** se probó el Módulo 04 (HU-13 a HU-16): 31 pruebas cumplidas con pedidos en todos los estados, una segunda cuenta que intentó ver datos ajenos (siempre se le negó el acceso) y las notificaciones del cliente y del administrador. Aparecieron 3 defectos (D-13: «Mis favoritos» sin precio y contando visitas falsas; D-14: el personalizado a «$ 0» en el detalle del pedido; D-15: etapas cumplidas sin marcar), corregidos y probados de nuevo.
- **6-nov:** se probó el Módulo 05 (HU-17 a HU-20, panel del administrador): 54 pruebas cumplidas con un administrador de prueba y un producto creado para la prueba. Aparecieron 7 defectos (D-16: una foto falsa se descartaba en silencio al editar; D-17: un color sin precio propio se quedaba con el precio viejo; D-18: flecha roja al pasar a «Precio a cotizar»; D-19: la lista decía «Producto eliminado» con un producto con ventas; D-20: el correo del invitado salía como su teléfono en reportes y CSV; D-21: los compradores invitados no aparecían en «quién lo compró»; D-22: un aviso del asistente seguía a la vista), corregidos y probados de nuevo. También se completó la prueba pendiente PR-06-10 y se corrigió información de la wiki (el campo «estilo» ya no existe). A pedido del Product Owner se agregó el botón «Agotado» en el panel: el producto sigue en el catálogo con su etiqueta, no se compra y sí se personaliza (PR-18-15).
- **6-nov:** se probó el Módulo 06 (HU-21, refacciones): 20 pruebas cumplidas con la galería, solicitudes de invitada y de cliente con cuenta, el panel y Mis refacciones. Aparecieron 5 defectos (D-23: datos del formulario sin apellido y con «Bogotá» fijo; D-24: precio negativo guardado; D-25: el precio no se avisaba al cliente; D-26: correo del invitado como «—» en la lista; D-27: botón «+ Agregar refacción» confuso), corregidos y probados de nuevo. Se corrigió la documentación de los estados de la refacción.
- **6-nov:** se probó el Módulo 07 (HU-22 a HU-25): 39 pruebas cumplidas y 1 pendiente del equipo (revisar el servicio que mantiene despierto el servidor). Un barrido automático de 115 páginas en 5 tamaños encontró un desborde (D-28); además se corrigieron el área táctil de 4 botones del celular (D-29) y los enlaces pegados del pie de Mi cuenta (D-30). Se midió que el servidor publicado responde en 0,34 s, pero a través de la tienda el cliente ve de 0,6 a 1,9 s por el alojamiento gratuito.
- **7-nov:** se probó el Módulo 08 (HU-26, reseñas): 16 pruebas cumplidas. Se corrigió el plural del resumen de opiniones del inicio, que decía «opiniónes» (D-31). Con esto quedan probadas las 31 historias: 321 pruebas cumplidas, 6 pendientes del equipo (correo real, verificación en dos pasos y el servicio que mantiene despierto el servidor) y 31 fallas corregidas, todas sin publicar todavía.
- **7-nov:** a pedido del Product Owner, **una sola descripción por material**: la descripción sale de las tarjetas de color a su propio bloque entre «Materiales» y «Colores», no cambia al reordenar los colores ni al elegir otro, y la ficha respeta los saltos de línea. Al publicar, de cada material queda solo la descripción de su color #1 y las de los demás colores se borran (con copia en el historial). 3 pruebas nuevas (PR-05-13, PR-18-16, PR-18-17); HU-05, HU-17 y HU-18 actualizadas.
- **20-nov:** a pedido del Product Owner, **Registro**: Reportes y Estadísticas se unen en una sola página con periodo (Este mes, 3 y 6 meses, todo), tarjetas conectadas a los estados (Pedidos nuevos, En preparación, Entregados, Por cobrar / Cobrado), ventas de pedidos y de refacciones por fecha de entrega, más vendidos y lista por estado. Nuevos: **abonos** con fecha y hora en pedidos y refacciones, **fecha de entrega**, cálculos con la hora de Colombia, y el primer estado se llama «Recibido» para el cliente y «Pedido nuevo» en el panel. 14 pruebas nuevas (PR-20-12 a PR-20-25), dos de ellas baterías automáticas con 168 comprobaciones (servidor, panel y cliente) que encontraron y corrigieron D-32 a D-35; por decisión del Product Owner los abonos de lo cancelado no cuentan en «Cobrado»; HU-20 actualizada y notas en HU-13, 15, 21 y 28. Sin publicar.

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
