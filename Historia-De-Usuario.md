Las historias de usuario describen las funcionalidades del sistema desde la perspectiva del usuario, explicando qué necesita hacer, por qué lo necesita y cuáles son los criterios que deben cumplirse para considerar que la funcionalidad está completa.

---

# 4. Historias de Usuario

Las historias de usuario describen las funcionalidades del sistema desde la perspectiva de quien lo usa, explicando qué necesita hacer, por qué lo necesita y cuáles son los criterios que deben cumplirse para considerar que la funcionalidad está completa y correctamente implementada.

---

## 4.1 Gestión de Usuarios

---

### HU-01 — Registro de Usuario

**Como:** visitante del sistema  
**Quiero:** poder crear una cuenta nueva ingresando mis datos personales  
**Para:** acceder a funcionalidades exclusivas como comprar muebles y recibir recomendaciones personalizadas  

**Descripción detallada**

El visitante llega al sitio web y desea crear una cuenta para poder comprar. Hace clic en el botón "Registrarse" del menú de navegación y el sistema le presenta un formulario donde debe ingresar su nombre completo, correo electrónico, contraseña y confirmación de contraseña. El visitante completa el formulario con sus datos y hace clic en el botón de registro. El sistema valida cada campo indicando si hay algún error. Si el correo no está registrado previamente y las contraseñas coinciden, el sistema crea la cuenta, cifra la contraseña antes de almacenarla y muestra una confirmación para que el usuario pueda iniciar sesión.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | El sistema debe validar que el correo tenga formato válido (que contenga "@" y un dominio completo). |
| 2 | La contraseña debe tener mínimo 8 caracteres para ser aceptada. |
| 3 | La contraseña y su confirmación deben ser idénticas; si no coinciden el sistema debe indicarlo claramente en el campo correspondiente. |
| 4 | Si el correo ya está registrado, el sistema debe mostrar un mensaje de error específico. |
| 5 | Todos los campos del formulario son obligatorios; si alguno está vacío el sistema no debe permitir el envío. |
| 6 | Tras el registro exitoso el sistema debe mostrar un mensaje de confirmación y redirigir al usuario a la página de inicio de sesión. |
| 7 | La contraseña debe almacenarse cifrada en la base de datos, nunca en texto plano. |

---

### HU-02 — Inicio de Sesión

**Como:** usuario registrado  
**Quiero:** poder iniciar sesión con mi correo y contraseña  
**Para:** acceder a mi cuenta y utilizar todas las funciones disponibles para clientes  

**Descripción detallada**

El usuario que ya tiene una cuenta llega al sitio y hace clic en "Iniciar sesión" en el menú. El sistema muestra un formulario con dos campos: correo electrónico y contraseña. El usuario ingresa sus credenciales y hace clic en el botón de ingreso. El sistema verifica que el correo exista y que la contraseña corresponda a esa cuenta. Si las credenciales son correctas, el sistema inicia la sesión y redirige al usuario a la página principal, donde puede ver su nombre en el menú y acceder al carrito, sus pedidos y las recomendaciones personalizadas.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | El sistema debe verificar las credenciales contra la base de datos de usuarios registrados. |
| 2 | Si el correo y la contraseña son correctos, el sistema debe iniciar la sesión y redirigir al usuario a la página principal. |
| 3 | Si las credenciales son incorrectas, el sistema debe mostrar un mensaje de error genérico sin especificar cuál dato es incorrecto. |
| 4 | El usuario autenticado debe ver su nombre en el menú de navegación como indicación de que ha iniciado sesión. |
| 5 | El sistema debe mantener la sesión activa mientras el usuario navega, sin pedirle que inicie sesión nuevamente en cada página. |
| 6 | El enlace "¿Olvidaste tu contraseña?" debe estar visible en la página de inicio de sesión. |

---

### HU-03 — Recuperación de Contraseña

**Como:** usuario registrado que olvidó su contraseña  
**Quiero:** poder recuperar el acceso a mi cuenta mediante mi correo electrónico  
**Para:** no perder el acceso a mi historial de pedidos y datos guardados  

**Descripción detallada**

El usuario intenta iniciar sesión pero no recuerda su contraseña. Hace clic en el enlace "¿Olvidaste tu contraseña?" en la página de inicio de sesión. El sistema le muestra un formulario donde debe ingresar su correo electrónico. El usuario lo ingresa y hace clic en "Enviar instrucciones". El sistema verifica si el correo existe, genera un enlace temporal de recuperación y lo envía al correo del usuario. El usuario abre su correo, hace clic en el enlace y el sistema lo redirige a un formulario donde puede establecer una nueva contraseña. Una vez guardada, el usuario puede iniciar sesión normalmente.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | Si el correo existe en la base de datos, el sistema debe enviar un correo con un enlace de recuperación. |
| 2 | El enlace de recuperación debe tener un tiempo de expiración definido; si ya venció el sistema debe informarlo e invitar al usuario a solicitar uno nuevo. |
| 3 | El sistema debe mostrar el mismo mensaje de confirmación tanto si el correo existe como si no, por razones de seguridad. |
| 4 | La nueva contraseña debe cumplir los mismos requisitos que en el registro (mínimo 8 caracteres). |
| 5 | Tras actualizar la contraseña exitosamente, el sistema debe confirmarlo y redirigir al inicio de sesión. |

---

### HU-04 — Gestión del Perfil Personal

**Como:** usuario registrado  
**Quiero:** poder actualizar mis datos personales y mis preferencias de estilo dentro del sistema  
**Para:** mantener mi información actualizada y mejorar la calidad de las recomendaciones que recibo  

**Descripción detallada**

El usuario desea actualizar su número de teléfono y además quiere mejorar sus recomendaciones indicando que prefiere muebles de estilo minimalista para dormitorio. Accede a "Mi perfil" desde el menú. El sistema muestra su información actual precargada en los campos. Actualiza el teléfono y guarda los cambios. Luego va a la sección de preferencias, selecciona "Minimalista" como estilo y "Dormitorio" como categoría favorita, y guarda. El sistema confirma los cambios y la próxima vez que acceda a recomendaciones verá sugerencias basadas en esas preferencias actualizadas.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | El usuario debe poder actualizar su nombre completo y teléfono desde la página de perfil. |
| 2 | El correo electrónico no debe ser editable directamente ya que es el identificador único de la cuenta. |
| 3 | El usuario debe poder cambiar su contraseña ingresando primero la contraseña actual como verificación de identidad. |
| 4 | La nueva contraseña debe cumplir el requisito mínimo de 8 caracteres. |
| 5 | El usuario debe poder seleccionar sus preferencias de estilo, categoría y material favorito. |
| 6 | Al guardar preferencias, el sistema de recomendaciones debe usarlas en las próximas sugerencias. |
| 7 | El sistema debe mostrar mensajes de confirmación al guardar tanto información personal como preferencias. |

---

### HU-05 — Cierre de Sesión Seguro

**Como:** usuario autenticado (cliente o administrador)  
**Quiero:** poder cerrar mi sesión cuando termine de usar el sistema  
**Para:** proteger mi cuenta y mis datos personales, especialmente en dispositivos compartidos  

**Descripción detallada**

El usuario ha terminado de usar la plataforma y desea salir de su cuenta. Hace clic en "Cerrar sesión" en el menú de navegación. El sistema termina la sesión activa de manera inmediata, elimina los datos de autenticación y redirige al usuario a la página de inicio como visitante. El menú de navegación muestra las opciones de visitante. Si el usuario intenta acceder a una página protegida después de cerrar sesión, el sistema lo redirige al inicio de sesión.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | La opción "Cerrar sesión" debe estar disponible en el menú para todos los usuarios autenticados. |
| 2 | Al cerrar sesión, el sistema debe terminar inmediatamente la sesión activa y limpiar los datos de autenticación. |
| 3 | El usuario debe ser redirigido a la página de inicio como visitante tras el cierre de sesión. |
| 4 | El menú debe actualizar sus opciones para mostrar las de visitante. |
| 5 | Si el usuario intenta acceder a una URL protegida después de cerrar sesión, el sistema debe redirigirlo a la página de inicio de sesión. |

---

## 4.2 Catálogo de Productos

---

### HU-06 — Exploración del Catálogo

**Como:** visitante o usuario registrado  
**Quiero:** poder navegar por el catálogo de muebles y aplicar filtros para encontrar lo que busco  
**Para:** descubrir productos que se adapten a mis necesidades sin tener que revisar todo el inventario manualmente  

**Descripción detallada**

El usuario accede al catálogo desde el menú de navegación. El sistema le muestra todos los muebles disponibles en formato de tarjetas con imagen, nombre y precio. El usuario desea encontrar muebles de sala de estilo moderno fabricados en tela. Utiliza el panel de filtros lateral y selecciona la categoría "Sala", el estilo "Moderno" y el material "Tela". El sistema actualiza la cuadrícula de productos automáticamente mostrando solo los muebles que cumplen esos criterios. El usuario también puede escribir en la barra de búsqueda para encontrar un producto específico por nombre.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | El catálogo debe mostrar todos los productos activos al cargarse por primera vez. |
| 2 | Los filtros de categoría, estilo, material y rango de precio deben funcionar de manera combinada. |
| 3 | Al aplicar filtros, la cuadrícula debe actualizarse sin recargar la página completa. |
| 4 | El sistema debe mostrar el número de productos encontrados después de aplicar los filtros. |
| 5 | Si ningún producto coincide con los filtros, el sistema debe mostrar un mensaje informativo y un botón para limpiar los filtros. |
| 6 | La barra de búsqueda debe filtrar productos por nombre o palabras clave presentes en la descripción. |

---

### HU-07 — Visualización del Detalle de un Producto

**Como:** visitante o usuario registrado  
**Quiero:** poder ver la información completa de un mueble que me interesa  
**Para:** tomar una decisión de compra informada antes de agregarlo al carrito  

**Descripción detallada**

El usuario encuentra un mueble en el catálogo que le interesa. Hace clic en "Ver detalle" y el sistema le muestra la página completa del producto. El usuario puede ver múltiples imágenes desde distintos ángulos haciendo clic en las miniaturas de la galería. Lee la descripción completa del producto, revisa sus especificaciones técnicas (dimensiones, material, peso) y ve el precio. Al final de la página el sistema muestra productos similares que podrían interesarle. Si el usuario está autenticado, ve el botón "Agregar al carrito"; si es visitante, ve un botón que le invita a iniciar sesión para comprar.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | La página de detalle debe mostrar al menos una imagen del producto y el precio de manera visible. |
| 2 | La galería de imágenes debe permitir cambiar la imagen principal haciendo clic en las miniaturas. |
| 3 | La descripción completa y las especificaciones técnicas deben estar visibles en la página. |
| 4 | La sección de productos relacionados debe mostrar al menos 3 productos similares. |
| 5 | Para usuarios autenticados, el botón "Agregar al carrito" debe estar visible y funcional. |
| 6 | Para visitantes, debe mostrarse un mensaje o botón que invite a iniciar sesión para poder comprar. |

---

## 4.3 Sistema de Recomendación

---

### HU-08 — Recibir Recomendaciones Personalizadas

**Como:** usuario registrado  
**Quiero:** recibir sugerencias de muebles que se adapten a mis gustos y preferencias  
**Para:** descubrir productos relevantes sin tener que buscarlos manualmente en el catálogo  

**Descripción detallada**

El usuario registrado ha indicado en su perfil que le gustan los muebles de estilo moderno para sala y dormitorio. Accede a la sección "Recomendaciones" desde el menú de navegación. El sistema analiza sus preferencias y el historial de productos que ha visitado, y le presenta una lista personalizada de muebles que coinciden con esos criterios. El usuario puede ver brevemente por qué cada producto fue recomendado. Si desea, puede actualizar sus preferencias directamente en esta página y el sistema regenera las recomendaciones de inmediato.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | La sección de recomendaciones debe ser accesible únicamente para usuarios autenticados. |
| 2 | Si el usuario tiene preferencias definidas, el sistema debe mostrar productos que coincidan con esas preferencias. |
| 3 | Si el usuario no tiene preferencias definidas o es nuevo, el sistema debe mostrar los productos más populares como recomendaciones iniciales. |
| 4 | Cada producto recomendado debe mostrarse con imagen, nombre y precio. |
| 5 | El usuario debe poder hacer clic en cualquier producto recomendado para ver su detalle completo. |
| 6 | El usuario debe poder actualizar sus preferencias directamente desde la sección de recomendaciones y ver cómo cambian las sugerencias. |

---

## 4.4 Carrito de Compras

---

### HU-09 — Agregar Productos al Carrito

**Como:** usuario registrado  
**Quiero:** poder agregar uno o más muebles a mi carrito de compras  
**Para:** acumular los productos que deseo comprar antes de confirmar el pedido  

**Descripción detallada**

El usuario encuentra un sofá en el catálogo que desea comprar. Accede a su detalle, decide que quiere 2 unidades, ajusta la cantidad en el selector y hace clic en "Agregar al carrito". El sistema muestra una notificación emergente confirmando que el producto fue agregado y actualiza el contador del carrito en el menú de navegación. El usuario continúa explorando el catálogo y agrega más productos. Cuando decide revisar su selección, hace clic en el ícono del carrito y puede ver todos los productos agregados con sus cantidades y subtotales.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | Solo los usuarios autenticados pueden agregar productos al carrito. |
| 2 | El usuario debe poder seleccionar la cantidad de unidades antes de agregar al carrito (mínimo 1). |
| 3 | Al agregar un producto, el sistema debe mostrar una notificación de confirmación. |
| 4 | El contador del carrito en el menú debe actualizarse inmediatamente para reflejar el nuevo total de artículos. |
| 5 | Si el usuario agrega el mismo producto dos veces, el sistema debe aumentar la cantidad en el carrito en lugar de crear un duplicado. |
| 6 | El carrito debe mantener los productos agregados durante toda la sesión del usuario. |

---

### HU-10 — Gestionar el Carrito de Compras

**Como:** usuario registrado con productos en el carrito  
**Quiero:** poder revisar, modificar cantidades y eliminar productos de mi carrito  
**Para:** ajustar mi selección antes de proceder al pedido  

**Descripción detallada**

El usuario accede a su carrito y ve que tiene 3 productos. Decide que quiere 2 unidades de uno de ellos en lugar de 1, por lo que aumenta la cantidad usando los botones del campo numérico. El sistema actualiza inmediatamente el subtotal de ese producto y el total general del carrito. El usuario también decide que ya no quiere uno de los otros productos y hace clic en "Eliminar". El sistema lo retira del carrito y recalcula el total. Satisfecho con su selección final, el usuario procede al pedido.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | El usuario debe poder aumentar o disminuir la cantidad de cada producto en el carrito. |
| 2 | Al cambiar la cantidad, el subtotal del producto y el total del carrito deben actualizarse de manera inmediata. |
| 3 | El usuario debe poder eliminar cualquier producto del carrito con el botón "Eliminar". |
| 4 | Al eliminar un producto, el total debe recalcularse automáticamente. |
| 5 | Si el carrito queda vacío, el sistema debe mostrar un mensaje amigable con un enlace al catálogo. |
| 6 | El resumen del carrito debe mostrar siempre el total actualizado antes de proceder al pedido. |

---

## 4.5 Pedidos

---

### HU-11 — Realizar un Pedido

**Como:** usuario registrado con productos en el carrito  
**Quiero:** poder confirmar un pedido de compra completando mis datos de entrega  
**Para:** adquirir los muebles que seleccioné y coordinar su entrega  

**Descripción detallada**

El usuario tiene productos en su carrito y decide hacer el pedido. Hace clic en "Realizar pedido" y el sistema lo guía por un proceso en pasos: primero confirma los productos y el total, luego ingresa los datos de entrega (nombre, dirección, ciudad, teléfono y notas opcionales) y finalmente revisa un resumen completo antes de confirmar. Al hacer clic en "Confirmar pedido", el sistema registra el pedido, vacía el carrito y muestra una página de confirmación con el número de pedido asignado. El usuario también recibe un correo de confirmación.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | Solo los usuarios autenticados con al menos un producto en el carrito pueden realizar pedidos. |
| 2 | El proceso debe guiar al usuario paso a paso y permitirle volver a pasos anteriores para corregir datos. |
| 3 | Los campos de datos de entrega (nombre, dirección, ciudad, teléfono) son obligatorios. |
| 4 | Al confirmar el pedido, el sistema debe asignar un número de pedido único. |
| 5 | El carrito debe vaciarse automáticamente después de confirmar el pedido. |
| 6 | El sistema debe mostrar una página de confirmación con el número de pedido y un mensaje de agradecimiento. |
| 7 | El pedido debe quedar registrado en la base de datos con estado "Pendiente". |
| 8 | El sistema debe enviar un correo de confirmación con el resumen del pedido al correo del usuario. |

---

### HU-12 — Ver Historial de Pedidos

**Como:** usuario registrado  
**Quiero:** poder consultar todos los pedidos que he realizado anteriormente  
**Para:** hacer seguimiento de mis compras y verificar el estado de cada una  

**Descripción detallada**

El usuario desea saber en qué estado está un pedido que realizó la semana pasada. Accede a "Mis pedidos" desde el menú. El sistema muestra una lista de todos sus pedidos ordenados por fecha, con el número de pedido, la fecha, el total y el estado actual de cada uno. El usuario hace clic en "Ver detalle" del pedido que le interesa y puede ver exactamente qué productos pidió, la dirección de entrega que proporcionó y el estado actual (por ejemplo: "En proceso").

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | La sección de historial debe ser accesible únicamente para usuarios autenticados. |
| 2 | El sistema debe mostrar todos los pedidos del usuario ordenados del más reciente al más antiguo. |
| 3 | Cada pedido en la lista debe mostrar: número de pedido, fecha, total y estado actual. |
| 4 | El usuario debe poder ver el detalle completo de cualquier pedido haciendo clic en él. |
| 5 | El estado del pedido debe reflejar los cambios realizados por el administrador. |
| 6 | Si el usuario no ha realizado ningún pedido, el sistema debe mostrar un mensaje amigable con enlace al catálogo. |

---

## 4.6 Panel de Administración

---

### HU-13 — Administrador Agrega un Nuevo Mueble

**Como:** administrador del sistema  
**Quiero:** poder registrar un nuevo mueble en el catálogo completando su información completa  
**Para:** que los clientes puedan ver y comprar el nuevo producto en la plataforma  

**Descripción detallada**

El administrador recibe un nuevo modelo de sofá que la empresa empezará a vender. Accede al panel de administración y hace clic en "Agregar nuevo producto". El sistema muestra un formulario vacío donde debe completar el nombre, descripción, categoría, precio, material, estilo, dimensiones y subir las fotos del sofá. Hace clic en "Guardar". El sistema valida los datos y registra el producto. Desde ese momento el nuevo sofá aparece en el catálogo público y los clientes pueden verlo y comprarlo.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | Solo los usuarios con rol de administrador pueden acceder al panel de administración. |
| 2 | El formulario debe incluir campos para nombre, descripción, categoría, precio, material, estilo, dimensiones e imágenes. |
| 3 | Los campos de nombre, categoría y precio son obligatorios; el formulario no puede guardarse sin ellos. |
| 4 | El administrador debe poder subir al menos una imagen del producto. |
| 5 | Al guardar el producto exitosamente, debe aparecer de inmediato en el catálogo público. |
| 6 | El sistema debe mostrar un mensaje de confirmación cuando el producto se haya guardado correctamente. |

---

### HU-14 — Administrador Edita o Elimina un Mueble

**Como:** administrador del sistema  
**Quiero:** poder modificar la información de un producto existente o retirarlo del catálogo  
**Para:** mantener el catálogo actualizado con información correcta y productos disponibles  

**Descripción detallada**

El administrador necesita actualizar el precio de un sofá porque cambió el costo de producción. Accede al panel de administración, busca el producto en la tabla y hace clic en "Editar". El sistema carga el formulario con los datos actuales del producto precargados. El administrador modifica el precio y hace clic en "Guardar". El sistema actualiza el producto y el nuevo precio queda visible en el catálogo. Más tarde, el administrador debe retirar otro mueble descontinuado: hace clic en "Eliminar", el sistema solicita confirmación y al confirmar el producto deja de aparecer en el catálogo.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | El administrador debe poder editar cualquier campo de un producto existente desde el panel. |
| 2 | Al guardar la edición, los cambios deben reflejarse inmediatamente en el catálogo público. |
| 3 | Antes de eliminar un producto, el sistema debe mostrar un cuadro de confirmación para evitar eliminaciones accidentales. |
| 4 | Al confirmar la eliminación, el producto debe dejar de aparecer en el catálogo público. |
| 5 | El sistema debe mostrar mensajes de confirmación tanto para la edición como para la eliminación. |

---

### HU-15 — Administrador Gestiona las Categorías

**Como:** administrador del sistema  
**Quiero:** poder crear, editar y eliminar las categorías del catálogo  
**Para:** mantener una organización clara de los productos que facilite la navegación de los clientes  

**Descripción detallada**

La empresa decide agregar una nueva línea de muebles para exteriores y necesita crear la categoría "Exterior" en el sistema. El administrador accede a la sección de categorías del panel, hace clic en "Agregar categoría", completa el nombre, una descripción breve y sube una imagen representativa. Guarda y la categoría queda disponible de inmediato en el menú de categorías del catálogo. También puede editar el nombre de una categoría existente o eliminar una que ya no esté en uso, con una advertencia si hay productos asociados.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | El administrador debe poder crear nuevas categorías con nombre, descripción e imagen. |
| 2 | Las categorías creadas deben aparecer de inmediato en el menú de navegación del catálogo. |
| 3 | El administrador debe poder editar el nombre, descripción e imagen de cualquier categoría. |
| 4 | Al intentar eliminar una categoría que tiene productos asociados, el sistema debe mostrar una advertencia indicando cuántos productos están vinculados a ella. |
| 5 | El sistema debe mostrar mensajes de confirmación para cada operación realizada. |

---

### HU-16 — Administrador Gestiona los Pedidos de Clientes

**Como:** administrador del sistema  
**Quiero:** poder revisar todos los pedidos realizados por los clientes y actualizar su estado  
**Para:** gestionar eficientemente las operaciones de despacho y mantener informados a los clientes  

**Descripción detallada**

El administrador inicia su jornada y accede al panel para revisar los pedidos del día. Filtra la tabla para ver solo los pedidos en estado "Pendiente". Revisa el primer pedido pendiente, consulta su detalle (productos, dirección y datos del cliente) y una vez que prepara el envío cambia el estado a "En proceso". El cliente, al consultar su historial de pedidos, verá reflejado el nuevo estado de su pedido.

**Criterios de aceptación**

| ID | Criterio |
|---|---|
| 1 | El administrador debe poder ver todos los pedidos del sistema en una tabla organizada. |
| 2 | El administrador debe poder filtrar los pedidos por estado y por rango de fechas. |
| 3 | Al hacer clic en "Ver detalle", el administrador debe ver la información completa del cliente, los productos pedidos con cantidades y precios, y la dirección de entrega. |
| 4 | El administrador debe poder cambiar el estado de cualquier pedido usando un selector de opciones. |
| 5 | El cambio de estado debe reflejarse inmediatamente y ser visible para el cliente en su historial de pedidos. |