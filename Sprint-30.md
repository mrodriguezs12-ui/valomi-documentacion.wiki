# Sprint 30 — 2 nov 2026 → 13 nov 2026

> **Release 3 — Operación comercial y confianza del cliente** · **Duración:** 2 semanas · **Capacidad:** Normal  
> **Product Owner:** Milton Jovanni Rodríguez Silva · **Scrum Master:** Adrián Camaño Delgado · **Developers:** ambos

---

## 🎯 Objetivo del sprint

**Terminar lo que da confianza al comprar (envío claro, avisos al negocio, términos y garantía) y dejar evidencia de que cada historia funciona.**

## 📊 Resumen *(cierre, 13-nov-2026)*

| Indicador | Valor |
|---|---|
| Puntos comprometidos | 35 (23 arrastrados del Sprint 29 + MEJ-43, DOC-04, MEJ-44 y MEJ-45, pedidos durante el sprint) |
| Puntos completados | **19** (54 %) |
| Puntos arrastrados al [Sprint 31](Sprint-31) | 16 (MEJ-35 a MEJ-42) |
| Puntos completados acumulados | 356 de 374 en el backlog |
| Puntos restantes del backlog | 18 (los 16 arrastrados + MEJ-14) |

---

## 🗂️ Sprint Backlog

| ID | Ítem | Hallazgo | Tipo | Pts | Responsable | Resultado |
|---|---|---|---|---|---|---|
| MEJ-32 | Correo al negocio por cada pedido, personalizado, refacción y cancelación del cliente — arrastrado | #9 | Mejora | 2 | Milton Rodríguez | ✅ Completado (publicado 4-nov) |
| MEJ-33 | Ciudad obligatoria al pagar + «Envío no incluido» en ficha, carrito, pago, confirmación y correo — arrastrado | #10 | Mejora | 2 | Adrián Camaño | ✅ Completado (publicado 4-nov) |
| MEJ-43 | Precio opcional al editar un producto (sin precio = «Precio a cotizar») + aviso de pago destacado en dorado | Urgente del Product Owner | Mejora | 2 | Milton Rodríguez | ✅ Completado (publicado 4-nov) |
| MEJ-34 | Página «Términos, envíos y garantía» (Ley 1480) — arrastrado | #11 | Mejora | 3 | Milton Rodríguez | ✅ Completado (publicado 7-nov) |
| MEJ-35 | Instrucciones después de comprar + «Confirmar pedido» + correo al pasar a «enviado» — arrastrado | #12 | Mejora | 3 | Adrián Camaño | ➡️ Pasa al Sprint 31 |
| MEJ-36 | Carrito del invitado con precios al día — arrastrado | #14 | Mejora | 2 | Adrián Camaño | ➡️ Pasa al Sprint 31 |
| MEJ-37 | Evitar pedidos duplicados cuando el servidor tarda — arrastrado | #15 | Mejora | 3 | Milton Rodríguez | ➡️ Pasa al Sprint 31 |
| MEJ-38 | Filtro de presupuesto máximo o rango doble — arrastrado | #17 | Mejora | 2 | Adrián Camaño | ➡️ Pasa al Sprint 31 — el Product Owner elige la opción |
| MEJ-39 | Rastreo de refacciones de invitado — arrastrado | #18 | Mejora | 2 | Milton Rodríguez | ➡️ Pasa al Sprint 31 |
| MEJ-40 | Imagen al compartir y dirección canónica por página — arrastrado | #19 | Mejora | 1 | Adrián Camaño | ➡️ Pasa al Sprint 31 |
| MEJ-41 | Círculos de color con nombres compuestos — arrastrado | #20 | Mejora | 1 | Adrián Camaño | ➡️ Pasa al Sprint 31 |
| MEJ-42 | Detalles visuales menores — arrastrado | #21 | Mejora | 2 | Milton Rodríguez | ➡️ Pasa al Sprint 31 |
| DOC-04 | Evidencias de funcionamiento por historia (capturas en computador y celular) + documento Word completo del proyecto | Pedido del Product Owner | Documentación | 5 | Ambos | ✅ Completado — las 31 historias probadas (324 pruebas, 31 fallas corregidas) y Word APA 7 generado; las 6 pruebas que requieren correo real o el celular del equipo pasan a DOC-05 (Sprint 31) |
| MEJ-44 | Botón «Agotado» en el panel: el producto sigue en el catálogo con su etiqueta, no se compra y sí se personaliza | Pedido del Product Owner (6-nov) | Mejora | 2 | Milton Rodríguez | ✅ Completado (publicado 7-nov) |
| MEJ-45 | Una sola descripción por material, con saltos de línea, independiente de los colores | Pedido del Product Owner (7-nov) | Mejora | 3 | Milton Rodríguez | ✅ Completado (publicado 7-nov, migración ejecutada) |

## 👥 Tareas y responsables

| Ítem | Tarea | Responsable |
|---|---|---|
| MEJ-32 · MEJ-33 · MEJ-43 | Explicar cada cambio al Product Owner e implementar tras su aprobación | según la tabla |
| MEJ-32 · MEJ-33 · MEJ-43 | Pruebas en local: invitado, cliente con cuenta y panel del administrador (con una cuenta de prueba temporal), correos con un servidor simulado, en celular, tablet, portátil con escala del 150 % y computador | el otro integrante |
| MEJ-32 · MEJ-33 · MEJ-43 | Publicación (primero el servidor, después la tienda) y verificación en el sitio real | Milton Rodríguez |
| DOC-04 | Piloto con el Módulo 01 (HU-01, 02, 03, 30, 31) antes de los otros 7 módulos | Ambos |
| DOC-04 · MEJ-44 · MEJ-45 | Publicación del lote de correcciones (primero el servidor, después la tienda) y verificación en el sitio real | Milton Rodríguez |

---

## 🗣️ Daily Scrum — resumen del sprint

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
- **7-nov:** publicados backend `f846238` y frontend `b78561e` con las 31 correcciones, la página de términos, el botón «Agotado» y la descripción única. La migración de descripciones corrió una vez en producción. Del 8 al 13 de noviembre no hubo actividad registrada.

## 🎬 Sprint Review *(13-nov-2026)*

Aceptado en producción el **4-nov**:
- ciudad obligatoria (en rojo con su mensaje si falta) y aviso de envío en la confirmación y el correo;
- correo al negocio por cada pedido, personalizado, refacción y cancelación;
- precio opcional al editar un producto;
- aviso «Sin cobros en línea» destacado en dorado.

Aceptado en producción el **7-nov**:
- página «Términos, envíos y garantía» enlazada desde la ficha, el pago, el inicio y Mi cuenta (MEJ-34). Por decisión del Product Owner, el aviso «Envío no incluido» salió de la ficha, el carrito y el pago: el detalle del envío vive en los términos;
- las 31 fallas encontradas por las pruebas por historia (DOC-04), con las 31 historias probadas en computador y celular y el documento Word APA 7 generado desde la wiki;
- botón «Agotado» (MEJ-44) y una sola descripción por material (MEJ-45).

No se aceptaron MEJ-35 a MEJ-42: no se empezaron y pasan al Sprint 31. Las 6 pruebas pendientes del equipo (correo real, verificación en dos pasos y el servicio que mantiene despierto el servidor) quedan como DOC-05, a cargo del Product Owner.

## 🔁 Retrospectiva *(13-nov-2026)*

| ✅ Qué funcionó | ⚠️ Qué mejorar | 🎯 Acción acordada |
|---|---|---|
| Probar cada historia con capturas encontró 31 fallas reales que ningún usuario había reportado. | MEJ-35 a MEJ-42 llevan dos sprints sin empezar porque los pedidos urgentes del Product Owner ocuparon el espacio. | Comprometer en el Sprint 31 solo lo arrastrado y lo que ya está hecho en local, y registrar cada pedido nuevo como ítem del backlog el mismo día. |
| Publicar por lotes: dos publicaciones verificadas (4 y 7-nov) en vez de una por arreglo. | Las 6 pruebas que dependen del correo real y del celular del equipo siguen sin hacerse. | El Product Owner las hace como DOC-05 en la primera semana del Sprint 31. |
| El Product Owner entregó a tiempo los datos del negocio y MEJ-34 dejó de estar bloqueado. | Del 8 al 13 de noviembre no hubo actividad registrada. | Revisar el tablero a mitad de sprint (miércoles de la semana 2). |

## 🔎 Evidencia verificable

- 4-nov-2026 — Backend `a02c525` «Correo al negocio por cada pedido, ciudad obligatoria y precio opcional al editar producto»; frontend `c637de2` «Ciudad obligatoria y aviso de envío, aviso de pago destacado y precio opcional».
- 4-nov-2026 — Verificado en producción: el servidor rechaza un pedido sin ciudad (`CIUDAD_OBLIGATORIA`); la tienda publicada (`main-4J2CEYBL.js`) muestra la ciudad en rojo con su mensaje sin enviar el pedido, el aviso dorado animado y «Envío no incluido» en la ficha y el carrito; el mensaje «El precio debe ser mayor que cero» ya no existe en el código publicado.
- 7-nov-2026 — Backend `f846238` «Pruebas por HU: correcciones, botón Agotado y una sola descripción por material»; frontend `b78561e`.
- 7-nov-2026 — Publicación verificada en el sitio real el mismo día; la migración de «una sola descripción por material» corrió una vez en producción.
- Wiki — sección «11. Pruebas» en las 31 historias y página [19. Plan de Pruebas](19.-Plan-de-Pruebas).

---

| | |
|---|---|
| **Sprint anterior** | [← Sprint 29](Sprint-29) |
| **Sprint siguiente** | [Sprint 31 →](Sprint-31) |
| **Índices** | [16. Metodología Scrum](16.-Metodología-Scrum) · [17. Product Backlog](17.-Product-Backlog) · [18. Métricas](18.-Métricas-del-Proyecto) |
