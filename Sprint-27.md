# Sprint 27 — 21 sep 2026 → 2 oct 2026

> **Release 3 — Operación comercial y confianza del cliente** · **Duración:** 2 semanas · **Capacidad:** Reducida — publicaciones del frontend congeladas desde el 21-sep  
> **Product Owner:** Milton Jovanni Rodríguez Silva · **Scrum Master:** Adrián Camaño Delgado · **Developers:** ambos

---

## 🎯 Objetivo del sprint

**Que el catálogo aguante el crecimiento sin gastar recursos de más, y que el negocio decida qué productos se ven primero.**

## 📊 Resumen

| Indicador | Valor |
|---|---|
| Puntos comprometidos | 21 |
| Puntos completados (velocidad) | **19** |
| Cumplimiento del compromiso | 90 % |
| Arrastrado | MEJ-18 |
| Puntos completados acumulados | 282 de 286 en el backlog |
| Puntos restantes del backlog | 4 |

> **Regla de conteo acordada por el Product Owner (18-oct-2026):** el trabajo hecho en el fin de semana que separa dos sprints (aquí, 19 y 20 de septiembre) cuenta en el sprint **siguiente**, igual que un ítem arrastrado cuenta en el sprint en que se termina.

---

## 🗂️ Sprint Backlog

| ID | Ítem | Tipo | Pts | Responsable | Resultado |
|---|---|---|---|---|---|
| MEJ-13 | Rotación de la llave de firma de sesiones (S2) — arrastrado del Sprint 26 | Mejora | 2 | Milton Rodríguez | ✅ Completado |
| MEJ-15 | Catálogo paginado y filtrado en el servidor, con índice en memoria (antes FUT-01) | Mejora | 5 | Milton Rodríguez | ✅ Completado |
| MEJ-16 | Portada del catálogo y estadísticas de productos más vistos y más vendidos | Mejora | 5 | Adrián Camaño | ✅ Completado |
| MEJ-17 | Casilla «Recordar mi correo» en el inicio de sesión | Mejora | 1 | Adrián Camaño | ✅ Completado |
| TEC-15 | Correo saliente: diagnóstico del bloqueo del servidor, tiempo límite y aviso real en «Recuperar contraseña» | Técnico | 2 | Milton Rodríguez | ✅ Completado |
| TEC-16 | Ahorro de recursos: videos del inicio bajo demanda y conexiones inactivas de la base de datos | Técnico | 2 | Adrián Camaño | ✅ Completado |
| TEC-17 | Correcciones en producción: código QR de la verificación en dos pasos y cambio de material dentro de la ficha | Técnico | 2 | Milton Rodríguez | ✅ Completado |
| MEJ-18 | Pestaña del carrito solo donde el cliente compra + descripción con «Ver más» en la ficha | Mejora | 2 | Adrián Camaño | ↪️ Arrastrado al Sprint 28 (no se pudo publicar) |

## 👥 Tareas y responsables

| Ítem | Tarea | Responsable |
|---|---|---|
| MEJ-13 | Crear la variable de la llave nueva en el servidor de producción y publicar | Milton Rodríguez |
| MEJ-13 | Verificar en producción que la firma de las sesiones valida con la llave pública nueva | Adrián Camaño |
| MEJ-15 | Índice del catálogo en memoria, paginación de a 12 y precarga de la página siguiente | Milton Rodríguez |
| MEJ-15 | Medición antes y después en producción y pruebas de regresión | Adrián Camaño |
| MEJ-16 | Conteo de visitas por producto, pantallas «Portada» y «Estadísticas» del panel | Adrián Camaño |
| MEJ-16 | Pruebas de aceptación (arrastre y flechas, celular) | Milton Rodríguez |
| MEJ-17 | Implementación | Adrián Camaño |
| MEJ-17 | Pruebas de regresión (cliente con cuenta, administrador con verificación en dos pasos) | Milton Rodríguez |
| TEC-15 | Diagnóstico del bloqueo de correo y mitigaciones | Milton Rodríguez |
| TEC-15 | Documentación del caso en la guía de publicación | Adrián Camaño |
| TEC-16 | Implementación | Adrián Camaño |
| TEC-16 | Pruebas de regresión | Milton Rodríguez |
| TEC-17 | Implementación | Milton Rodríguez |
| TEC-17 | Pruebas en la compilación de producción | Adrián Camaño |
| MEJ-18 | Implementación | Adrián Camaño |
| MEJ-18 | Pruebas en las 10 rutas públicas | Milton Rodríguez |

---

## 🗣️ Daily Scrum — resumen del sprint

- **Impedimento 1 — correo bloqueado en producción.** «¿Olvidaste tu contraseña?» giraba un minuto y terminaba en error. Se comprobó que la contraseña del correo era correcta (autenticaba en menos de un segundo) y que el problema era el plan gratis del servidor, que bloquea la salida de correo. Se puso un tiempo límite corto y el sitio dejó de quedarse colgado; la solución de fondo quedó en el backlog (resuelta en el Sprint 29 con TEC-18).
- **Impedimento 2 — créditos de publicación agotados.** El 21-sep el plan gratis de Netlify se quedó sin créditos (cada publicación cuesta 15 de 300 al mes). El sitio siguió funcionando, pero los cambios nuevos del frontend dejaron de publicarse sin ningún mensaje de error; se detectó descargando el archivo servido y buscando el cambio en él. MEJ-18 quedó programado y sin publicar.
- Del 22-sep al 2-oct no hay commits en los repositorios ni cambios en la documentación: con el frontend congelado no se acumuló trabajo sin publicar.

## 🎬 Sprint Review

Se demostró el catálogo pidiendo de a 12 productos al servidor (en producción, de 2,51 s a 0,39 s y de 8.283 B a 4.777 B por petición), la precarga que hace instantáneo «Ver más», las pantallas «Portada» (fijar el orden de los productos arrastrando o con flechas) y «Estadísticas» (más vistos y más vendidos en 7, 30 o 90 días), la casilla «Recordar mi correo», el código QR de la verificación en dos pasos funcionando en el sitio real y la llave de sesiones rotada y verificada en producción. MEJ-18 no se aceptó porque no estaba publicado: vuelve al Sprint 28.

## 🔁 Retrospectiva

| ✅ Qué funcionó | ⚠️ Qué mejorar | 🎯 Acción acordada |
|---|---|---|
| Medir en producción antes y después dejó claro el valor del catálogo paginado. | Publicar cada arreglo por separado agotó los créditos en una sola jornada. | **Publicar por lotes**: acumular cambios, probarlos en local y publicar solo cuando el Product Owner diga «sube». |
| Probar la compilación de producción encontró el fallo del QR que en desarrollo no aparecía. | Un fallo de correo sin mensaje claro se confundió con un error de conexión. | Diagnosticar primero la causa (credencial mala = rechazo inmediato; bloqueo = espera larga) y mostrar siempre el aviso real del servidor. |

## 🔎 Evidencia verificable

- 18-sep-2026 (viernes, 16:45) — Backend «S2: rotar la llave del JWT y sacar la privada del repositorio»; publicado el 19-sep con la variable creada en el servidor.
- 19-sep-2026 — Frontend «Casilla "Recordar mi correo" en el inicio de sesión» y «Recuperar contraseña: mostrar el aviso real del servidor»; backend «Correo: no dejar la petición colgada si el SMTP no responde».
- 20-sep-2026 — Backend «Soltar las conexiones inactivas al minuto…», «Catálogo paginado en el servidor, con índice en memoria» y «Portada del catálogo, visitas por producto y estadísticas»; frontend «Los videos de la home solo se descargan si el cliente pulsa play», «Catálogo: pedir de a 12 productos…», «Panel: pantallas de Portada del catálogo y Estadísticas», «Arreglar el código QR de la verificación en dos pasos en producción» y «Catálogo: cambiar de material dentro de la ficha…» (último publicado: `a01736d`).
- 20 y 21-sep-2026 — Frontend `ce4d111` «La pestaña del carrito solo aparece donde el cliente está comprando» y `5171234` «Ficha: descripción con "Ver más"…»: subidos al repositorio pero **sin publicar** por falta de créditos.

---

| | |
|---|---|
| **Sprint anterior** | [← Sprint 26](Sprint-26) |
| **Sprint siguiente** | [Sprint 28 →](Sprint-28) |
| **Índices** | [16. Metodología Scrum](16.-Metodología-Scrum) · [17. Product Backlog](17.-Product-Backlog) · [18. Métricas](18.-Métricas-del-Proyecto) |
