Historias de Usuario

Las historias de usuario describen las funcionalidades del sistema desde la perspectiva del usuario, explicando qué necesita hacer, por qué lo necesita y cuáles son los criterios que deben cumplirse para considerar que la funcionalidad está completa.

---

## HU-01 — Registro de Usuario

**Como:** visitante del sistema  
**Quiero:** poder crear una cuenta nueva ingresando mis datos personales  
**Para:** acceder a funcionalidades exclusivas como comprar muebles y recibir recomendaciones personalizadas  

### Descripción detallada
El visitante llega al sitio web y desea crear una cuenta para poder comprar. Hace clic en el botón "Registrarse" del menú de navegación y el sistema le presenta un formulario donde debe ingresar su nombre completo, correo electrónico, contraseña y confirmación de contraseña.

El visitante completa el formulario con sus datos reales y hace clic en el botón de registro. El sistema valida cada campo en tiempo real mientras el usuario escribe, indicando si hay algún error.

Al enviar el formulario, el sistema verifica que el correo no esté ya registrado y que las contraseñas coincidan. Si todo es correcto, se crea la cuenta y el usuario recibe confirmación de que puede iniciar sesión.

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | El sistema debe validar que el correo electrónico tenga un formato válido(que contenga "@" y un dominio completo). |
| CA2 | La contraseña debe tener mínimo 8 caracteres para ser aceptada. |
| CA3 | La contraseña y la confirmación de contraseña deben ser idénticas; si no coinciden, el sistema debe indicarlo claramente. |
| CA4 | Si el correo ya está registrado, el sistema debe mostrar un mensaje de error específico indicando que ya existe una cuenta con ese correo. |
| CA5 | Todos los campos del formulario son obligatorios; si alguno está vacío, el sistema no debe permitir el envío. |
| CA6 | Tras el registro exitoso, el sistema debe mostrar un mensaje de confirmación y redirigir al usuario a la página de inicio de sesión. |

---

## HU-02 — Inicio de Sesión

**Como:** usuario registrado  
**Quiero:** poder iniciar sesión con mi correo y contraseña  
**Para:** acceder a mi cuenta y utilizar todas las funciones disponibles para clientes  

### Descripción detallada
El usuario que ya tiene una cuenta llega al sitio y hace clic en "Iniciar sesión" en el menú. 

El sistema muestra un formulario con dos campos: correo electrónico y contraseña. 

El usuario ingresa sus credenciales y hace clic en el botón de ingreso. 

El sistema verifica que el correo exista y que la contraseña corresponda a ese correo.

Si las credenciales son correctas, el sistema inicia la sesión y redirige al usuario a la página principal, donde ahora puede ver su nombre en el menú, acceder al carrito, a sus pedidos y a las recomendaciones personalizadas.

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | El sistema debe verificar las credenciales contra la base de datos de usuarios registrados.|
| CA2 | Si el correo y la contraseña son correctos, el sistema debe iniciar la sesión y redirigir al usuario a la página principal. |
| CA3 | Si las credenciales son incorrectas, el sistema debe mostrar un mensaje de error genérico sin especificar cuál dato es incorrecto (por razones de seguridad).|
| CA4 | El usuario autenticado debe poder ver su nombre en el menú de navegación como indicación visual de que ha iniciado sesión correctamente. |
| CA5 | El sistema debe mantener la sesión activa mientras el usuario navega por el sitio, sin pedirle que inicie sesión nuevamente en cada página. |
| CA6 | El enlace "¿Olvidaste tu contraseña?" debe estar visible en la página de inicio de sesión. |

---

## HU-03 — Exploración del Catálogo

**Como:** visitante o usuario registrado  
**Quiero:** navegar por el catálogo de muebles aplicando filtros  
**Para:** encontrar productos que se adapten a mis preferencias  

### Descripción detallada
El usuario accede al catálogo desde el menú de navegación. El sistema le muestra todos los muebles disponibles en tarjetas con imagen, nombre y precio.

El usuario puede utilizar filtros como categoría, estilo, material y precio. También puede usar una barra de búsqueda para encontrar productos específicos.

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | El catálogo debe mostrar todos los productos activos al cargarse. |
| CA2 | Los filtros deben poder combinarse entre sí. |
| CA3 | Los resultados deben actualizarse sin recargar la página. |
| CA4 | El sistema debe mostrar el número de productos encontrados. |
| CA5 | Si no hay resultados, debe mostrarse un mensaje informativo. |
| CA6 | La barra de búsqueda debe permitir buscar por nombre o palabras clave. |

---

## HU-04 — Visualización del Detalle de un Producto

**Como:** visitante o usuario registrado  
**Quiero:** ver la información completa de un producto  
**Para:** tomar una decisión de compra informada  

### Descripción detallada
El usuario selecciona un mueble desde el catálogo y accede a la página de detalle del producto.

Allí puede ver imágenes, descripción completa, especificaciones técnicas y precio.

También se muestran productos relacionados.

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | La página debe mostrar imagen y precio visible del producto. |
| CA2 | La galería debe permitir cambiar la imagen principal. |
| CA3 | La descripción completa del producto debe mostrarse. |
| CA4 | Las especificaciones técnicas deben estar organizadas. |
| CA5 | Deben mostrarse al menos 3 productos relacionados. |
| CA6 | Usuarios autenticados deben ver el botón "Agregar al carrito". |
| CA7 | Visitantes deben ver un mensaje invitando a iniciar sesión. |

---

## HU-05 — Recibir Recomendaciones Personalizadas

**Como:** usuario registrado  
**Quiero:** recibir sugerencias de muebles según mis gustos  
**Para:** descubrir productos relevantes  

### Descripción detallada
El usuario accede a la sección de recomendaciones. El sistema analiza preferencias y comportamiento previo para sugerir productos relevantes.

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | La sección solo debe estar disponible para usuarios autenticados. |
| CA2 | El sistema debe usar las preferencias del perfil del usuario. |
| CA3 | Si no existen preferencias, debe mostrar productos populares. |
| CA4 | Cada producto recomendado debe mostrar imagen, nombre y precio. |
| CA5 | El usuario debe poder acceder al detalle del producto. |
| CA6 | El usuario debe poder actualizar sus preferencias. |

---

## HU-06 — Agregar Productos al Carrito

**Como:** usuario registrado  
**Quiero:** agregar muebles al carrito  
**Para:** comprarlos posteriormente  

### Descripción detallada
El usuario selecciona un producto, define la cantidad y lo agrega al carrito. El sistema actualiza el contador del carrito y confirma la acción.

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | Solo usuarios autenticados pueden agregar productos al carrito. |
| CA2 | Debe poder seleccionarse la cantidad antes de agregar. |
| CA3 | El sistema debe mostrar confirmación al agregar. |
| CA4 | El contador del carrito debe actualizarse automáticamente. |
| CA5 | Si se agrega el mismo producto, se incrementa la cantidad. |
| CA6 | Los productos deben mantenerse durante la sesión. |

---

## HU-07 — Realizar un Pedido

**Como:** usuario registrado con productos en el carrito  
**Quiero:** confirmar un pedido  
**Para:** comprar los productos seleccionados  

### Descripción detallada
El usuario revisa el carrito, completa los datos de entrega y confirma el pedido.

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | Solo usuarios autenticados pueden realizar pedidos. |
| CA2 | Debe existir al menos un producto en el carrito. |
| CA3 | Los datos de entrega son obligatorios. |
| CA4 | El sistema debe generar un número de pedido único. |
| CA5 | El carrito debe vaciarse después del pedido. |
| CA6 | Debe mostrarse una página de confirmación. |
| CA7 | El pedido debe guardarse con estado "Pendiente". |

---

## HU-08 — Ver Historial de Pedidos

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | Solo usuarios autenticados pueden acceder al historial. |
| CA2 | Los pedidos deben mostrarse ordenados por fecha. |
| CA3 | Cada pedido debe mostrar número, fecha, total y estado. |
| CA4 | El usuario debe poder ver el detalle del pedido. |
| CA5 | Si no hay pedidos, debe mostrarse un mensaje amigable. |

---

## HU-09 — Administrador Agrega un Nuevo Mueble

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | Solo administradores pueden acceder al panel. |
| CA2 | El formulario debe incluir nombre, descripción, categoría, precio, material, estilo y dimensiones. |
| CA3 | Nombre, categoría y precio son obligatorios. |
| CA4 | Debe permitirse subir al menos una imagen. |
| CA5 | El producto debe aparecer en el catálogo tras guardarse. |
| CA6 | Debe mostrarse un mensaje de confirmación. |

---

## HU-10 — Administrador Gestiona Pedidos

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | El administrador debe ver todos los pedidos. |
| CA2 | Debe poder filtrar pedidos por estado. |
| CA3 | Debe poder ver el detalle completo del pedido. |
| CA4 | Debe poder cambiar el estado del pedido. |
| CA5 | El cambio debe reflejarse inmediatamente para el cliente. |

---

## HU-11 — Cierre de Sesión Seguro

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | La opción cerrar sesión debe estar disponible. |
| CA2 | El sistema debe terminar la sesión inmediatamente. |
| CA3 | El usuario debe ser redirigido al inicio. |
| CA4 | El menú debe mostrar opciones de visitante. |
| CA5 | Las páginas protegidas deben redirigir al login. |

---

## HU-12 — Gestión del Perfil Personal

### Criterios de aceptación

| ID | Criterio |
|----|---------|
| CA1 | El usuario debe poder actualizar nombre y teléfono. |
| CA2 | El correo electrónico no debe ser editable. |
| CA3 | El cambio de contraseña requiere la contraseña actual. |
| CA4 | La nueva contraseña debe tener mínimo 8 caracteres. |
| CA5 | El usuario debe poder definir preferencias de estilo, categoría y material. |
| CA6 | Las recomendaciones deben usar esas preferencias. |
| CA7 | El sistema debe mostrar confirmación al guardar cambios. |

---