
## 1. Identificación
 
| Campo | Valor |
|---|---|
| **Identificador** | HU-02 |
| **Nombre** | Inicio de Sesión |
| **PU — Talla** | S — Pequeño (estimado: 1-2 días de desarrollo) |
| **Prioridad** | Alta — acceso a cuenta, carrito e historial |
| **Módulo del Sistema** | Módulo 01 — Gestión de Usuarios y Autenticación |
| **Actor Principal** | Cliente registrado / Administrador |
| **Responsable** | @AdrianCamano |
| **RF Relacionados** | RF-02 — Autenticación con correo y contraseña con sesión JWT. RF-03 — Bloqueo tras 5 intentos fallidos. |
 
---
 
## 2. Estado de Implementación
 
| Capa | Estado | Detalle |
|---|---|---|
| Backend — Quarkus 3 | ✅ COMPLETO | `AuthService.login()` con `BCrypt.matches()` para verificar contraseña. Bloqueo por 5 intentos fallidos. JWT generado con rol del usuario. Endpoint activo: `POST /api/auth/login` |
| Base de datos — PostgreSQL 18 | ✅ COMPLETO | Tabla `usuarios` con columnas `intentos_fallidos` y `bloqueado_hasta` para control de acceso. Contraseña almacenada como hash BCrypt, nunca en texto plano. |
| Frontend — Angular 17+ | ✅ COMPLETO | Componente standalone `Login` en `src/app/pages/login/login.ts` con 2 campos, validaciones en blur, toggle ver/ocultar contraseña e integración HTTP al backend. |
| Ruta Angular | ✅ COMPLETO | Ruta `/login` registrada en `app.routes.ts`. Redirige a `/admin` si `rol=administrador` o a `/catalogo` si `rol=cliente` tras login exitoso. |
| Estilos UI | ✅ COMPLETO | Variables globales en `styles.css`. Fondo negro `#000000`, botones y acentos dorado `#C9A84C`. Responsive desde 360px. |
| Fix CORS | ✅ RESUELTO | Eliminado `CorsFilter.java` que duplicaba headers CORS. Agregados permisos públicos para `/api/auth/login` y `/api/auth/registro` en `application.properties`. |
| Fix Hash BCrypt | ✅ RESUELTO | Hash regenerado con prefijo `$2a$` compatible con `BcryptUtil` de Quarkus. UPDATE aplicado en pgAdmin sobre la tabla `usuarios`. |
 
---
 
## 3. Descripción
 
> **COMO** cliente registrado o administrador, **QUIERO** iniciar sesión de forma segura con mi correo y contraseña, **PARA** acceder a mi cuenta personal, mis cotizaciones guardadas, el historial de pedidos y, en caso de ser administrador, al panel de gestión de Muebles Valomi.
 
---
 
## 4. Criterios de Aceptación
 
| ID | Criterio de aceptación | Estado |
|---|---|---|
| **CA-01** | El formulario contiene exactamente 2 campos obligatorios: Correo electrónico y Contraseña. No se permite enviar con alguno vacío. | ✅ IMPLEMENTADO |
| **CA-02** | El campo Correo valida formato básico con `@` y dominio con punto antes de enviar. Validación al perder el foco (blur). | ✅ IMPLEMENTADO |
| **CA-03** | Si las credenciales son incorrectas el sistema muestra: `Correo o contraseña incorrectos.` Sin especificar cuál falló, por seguridad. | ✅ IMPLEMENTADO |
| **CA-04** | Tras 5 intentos fallidos, el sistema bloquea el acceso por 15 minutos. El backend marca `bloqueado_hasta` en la tabla `usuarios`. | ✅ IMPLEMENTADO |
| **CA-05** | El campo Contraseña incluye botón toggle (ícono ojo) que alterna entre mostrar y ocultar el texto. | ✅ IMPLEMENTADO |
| **CA-06** | Al autenticarse exitosamente, el token JWT se almacena en `localStorage` bajo la clave `valomi_token`. | ✅ IMPLEMENTADO |
| **CA-07** | El token JWT contiene el claim `rol`. Si `rol = administrador` el sistema redirige a `/admin`. Si `rol = cliente` redirige a `/catalogo`. | ✅ IMPLEMENTADO |
| **CA-08** | Los datos del usuario (`id`, `nombre`, `correo`, `rol`) se guardan en `localStorage` bajo la clave `valomi_usuario`. | ✅ IMPLEMENTADO |
| **CA-09** | El botón **Ingresar** muestra spinner y se deshabilita mientras la petición al backend está en curso. | ✅ IMPLEMENTADO |
| **CA-10** | El formulario incluye el enlace `¿Olvidaste tu contraseña?` en dorado que dirige a `/recuperar-contrasena`. | ✅ IMPLEMENTADO |
| **CA-11** | El formulario incluye el enlace `¿No tienes cuenta? Regístrate` en dorado que dirige a `/registro`. | ✅ IMPLEMENTADO |
| **CA-12** | Los mensajes de error se muestran en línea en rojo debajo del campo correspondiente sin borrar los demás campos ni recargar la página. | ✅ IMPLEMENTADO |
 
---
 
## 5. Campos del Formulario — Implementación Real
 
| Campo | Tipo HTML | Obligatorio | Regla de validación | Mensaje de error |
|---|---|---|---|---|
| Correo electrónico | `email` | Sí | Debe contener `@` y un dominio con punto. Ejemplo válido: `tapiceriavalomi@gmail.com`. Validación en blur y al enviar. | `Ingresa un correo electrónico válido.` |
| Contraseña | `password` / `text` | Sí | Mínimo 1 carácter. Incluye botón toggle para mostrar/ocultar. No valida complejidad en login (solo en registro). | `La contraseña es obligatoria.` |
 
---
 
## 6. Flujo Principal Implementado
 
| Paso | Descripción de la acción |
|---|---|
| 1 | El usuario navega a `localhost:4200/login` directamente o es redirigido desde una ruta protegida (carrito, admin, historial). |
| 2 | Angular renderiza el componente `Login` sobre fondo negro `#000000` con logo dorado y tarjeta del formulario en `#1A1A1A`. |
| 3 | El usuario ingresa su correo y contraseña. Las validaciones de formato se ejecutan al perder el foco (evento `blur`). |
| 4 | El usuario hace clic en **Ingresar**. El método `onSubmit()` valida los 2 campos antes de enviar. |
| 5 | Si hay error de formato: se muestra el mensaje en línea en rojo debajo del campo. El formulario NO se envía. |
| 6 | Si el formulario es válido: el botón muestra spinner y se deshabilita (`cargando = true`). |
| 7 | Angular llama a `POST http://localhost:8080/api/auth/login` con body JSON: `{ correo, contrasena }`. |
| 8 | El backend `AuthService` verifica el correo en la tabla `usuarios`, compara la contraseña con `BcryptUtil.matches()`. |
| 9 | Si las credenciales son válidas: el backend retorna HTTP 200 con token JWT y objeto `usuario {id, nombre, correo, rol}`. |
| 10 | Angular almacena `valomi_token` y `valomi_usuario` en `localStorage`. |
| 11 | Angular lee el rol del usuario. Si `rol = 'administrador'` navega a `/admin`. Si `rol = 'cliente'` navega a `/catalogo`. |
 
---
 
## 7. Flujo Alterno y Manejo de Errores
 
| Escenario | Respuesta HTTP | Acción del sistema |
|---|---|---|
| Credenciales incorrectas | `HTTP 401` | El mensaje global muestra en rojo: `Correo o contraseña incorrectos.` No especifica cuál falló por seguridad. |
| Cuenta bloqueada (5 intentos) | `HTTP 423` | La variable `bloqueado = true` activa el mensaje naranja: `Demasiados intentos fallidos. Intenta de nuevo en 15 minutos.` |
| Cuenta desactivada por admin | `HTTP 403` | El mensaje global muestra: `Tu cuenta ha sido desactivada. Contacta a soporte.` |
| Error de servidor | `HTTP 500` | El mensaje global muestra: `Ocurrió un error inesperado. Intenta de nuevo.` El botón se rehabilita. |
| Sin conexión al backend | Network Error | El bloque `catch` del `subscribe` muestra el mensaje de error global. El spinner desaparece y el usuario puede reintentar. |
| CORS duplicado (resuelto) | Bloqueado en navegador | Corregido eliminando `CorsFilter.java` y configurando permisos públicos en `application.properties` de Quarkus. |
 
---
 
## 8. Endpoint REST Utilizado
 
| Método | URL completa | Body JSON enviado | Auth requerida |
|---|---|---|---|
| `POST` | `http://localhost:8080/api/auth/login` | `{ correo, contrasena }` | ❌ No requerida — endpoint público. El usuario no tiene token antes de autenticarse. |
 
### Respuesta exitosa (HTTP 200)
 
```json
{
  "mensaje": "Sesión iniciada correctamente",
  "token": "eyJ...",
  "usuario": {
    "id": 1,
    "nombre": "Juan",
    "correo": "juan@ejemplo.com",
    "rol": "administrador"
  }
}
```
 
---
 
## 9. Especificación de Colores UI
 
| Elemento de la interfaz | Color HEX / Variable CSS | Descripción de uso |
|---|---|---|
| Fondo de la página `/login` | `#000000` — `var(--negro)` | Fondo completo. `background-color: var(--negro)` |
| Tarjeta del formulario | `#1A1A1A` — `var(--negro-suave)` | Contenedor del formulario. `border-radius: 12px`. `border: 1px solid #2a2a2a` |
| Logo MUEBLES VALOMI | `#C9A84C` — `var(--dorado)` | Tipografía del logo. `letter-spacing: 3px`. `font-weight: 700` |
| Botón «Ingresar» (fondo) | `#C9A84C` — `var(--dorado)` | Fondo del botón principal. Texto negro. Hover: `#B8963E` — `var(--dorado-hover)` |
| Borde de campo en foco | `#C9A84C` — `var(--dorado)` | `border-color` cuando el input tiene el foco activo |
| Borde de campo con error | `#C0392B` — `var(--rojo-error)` | `border-color` cuando la validación del campo falla |
| Mensaje de error inline | `#C0392B` — `var(--rojo-error)` | Texto de 12px que aparece con animación `fadeIn 0.2s` |
| Mensaje de error global | `#C0392B` — `var(--rojo-error)` | Caja roja con fondo `rgba(192,57,43,0.1)` debajo de los campos |
| Mensaje de bloqueo | `#E67E22` — Naranja | Caja naranja con fondo `rgba(230,126,34,0.1)` cuando la cuenta está bloqueada |
| Enlace «¿Olvidaste tu contraseña?» | `#C9A84C` — `var(--dorado)` | Alineado a la derecha debajo del campo contraseña. `font-size: 13px` |
| Enlace «¿No tienes cuenta?» | `#C9A84C` — `var(--dorado)` | Centrado al fondo del formulario. `font-size: 13px` |
| Texto en los inputs | `#FFFFFF` — `var(--blanco)` | Color del texto ingresado por el usuario |
| Placeholder de los inputs | `#888888` — `var(--gris-placeholder)` | Texto de guía antes de que el usuario empiece a escribir |
| Spinner de carga en botón | `#000000` borde animado | Círculo animado de 20px sobre fondo dorado. `animation: spin 0.7s linear infinite` |
 
---
 
## 10. Archivos Creados y Modificados
 
| Archivo | Acción | Contenido / Cambio realizado |
|---|---|---|
| `src/app/pages/login/login.ts` | 🆕 CREADO | Componente standalone con lógica de validación, toggle de visibilidad y llamada HTTP al backend. Redirige por rol (`administrador → /admin`, `cliente → /catalogo`). |
| `src/app/pages/login/login.html` | 🆕 CREADO | Template del formulario con `ngModel`, validaciones en `blur`, toggle ojo, mensajes de error globales e inline, y spinner en el botón. |
| `src/app/pages/login/login.css` | 🆕 CREADO | Estilos: fondo negro, card oscura, inputs con borde dorado al focus, mensajes de error rojo y bloqueo naranja, botón dorado y spinner. |
| `src/app/app.routes.ts` | ✏️ MODIFICADO | Agregada ruta `{ path: 'login', component: Login }`. |
| `src/main/resources/application.properties` | ✏️ MODIFICADO | Agregados permisos públicos para `/api/auth/login` y `/api/auth/registro`. Habilitado paso de preflight `OPTIONS` sin autenticación. |
| `src/main/java/com/valomi/security/CorsFilter.java` | ❌ ELIMINADO | Eliminado para resolver el conflicto de headers CORS duplicados con el mecanismo nativo de Quarkus. |
| `PostgreSQL — tabla usuarios` | ✏️ MODIFICADO | Hash BCrypt actualizado con prefijo `$2a$` compatible con `BcryptUtil` de Quarkus. Contraseña del administrador: `xxxxx.xxx.xxx`. |
 
---
 
## 11. Tabla INVEST — Calidad de la Historia
 
| Criterio | Cumple | Justificación |
|---|---|---|
| **I — Independiente** | ✅ Sí | Se desarrolló sin depender de otras historias activas. El formulario, las validaciones y el endpoint son autocontenidos. Solo requiere que el usuario exista (HU-01 ya completada). |
| **N — Negociable** | ✅ Sí | El número de intentos antes del bloqueo (5), el tiempo de bloqueo (15 min) y la redirección post-login pueden ajustarse sin rediseñar la historia. |
| **V — Valiosa** | ✅ Sí | Sin login no hay acceso al carrito, cotizaciones guardadas ni panel de administración. Es la segunda función más crítica del sistema tras el registro. |
| **E — Estimable** | ✅ Sí | Talla S cumplida. Backend ya existía. Frontend requirió aproximadamente 3 horas: formulario, validaciones, CSS, fix de CORS y actualización del hash en la BD. |
| **S — Small (Pequeña)** | ✅ Sí | Dos campos, un endpoint, una redirección por rol. Completada en una sola sesión de trabajo incluyendo resolución de los problemas técnicos. |
| **T — Testeable** | ✅ Sí | Todos los criterios son verificables: credenciales correctas → 200 y redirección por rol, incorrectas → 401, bloqueo → 423, token en `localStorage`, enlace a `/registro` funcional. |
 
---
 
