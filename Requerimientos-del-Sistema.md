Los requerimientos definen las funciones, características y restricciones de calidad que el sistema debe cumplir para satisfacer las necesidades identificadas. Se clasifican en dos tipos:

- **Requerimientos Funcionales (RF):** describen qué debe hacer el sistema, es decir, las acciones y comportamientos que el sistema debe ejecutar.
- **Requerimientos No Funcionales (RNF):** describen cómo debe comportarse el sistema en términos de calidad, rendimiento, seguridad y usabilidad.

---

# Requerimientos Funcionales

---

## Gestión de Usuarios

---

#### RF-01 — Registro de Usuarios

**Descripción**

El sistema debe permitir que un usuario visitante pueda crear una cuenta nueva para acceder a funcionalidades avanzadas como realizar compras y recibir recomendaciones personalizadas.

**Elementos del formulario de registro**

- Campo de texto para el **nombre completo** del usuario.
- Campo de texto para el **correo electrónico**, que será el identificador único de la cuenta.
- Campo de texto para la **contraseña**, con ocultamiento de caracteres.
- Campo de texto para la **confirmación de contraseña**.
- Botón de acción **"Registrarse"**.
- Enlace hacia la página de **inicio de sesión** para usuarios que ya tienen cuenta.

**Flujo de funcionamiento**

1. El visitante hace clic en "Registrarse" desde el menú de navegación.
2. El sistema muestra el formulario de registro.
3. El usuario completa todos los campos requeridos.
4. El usuario hace clic en el botón "Registrarse".
5. El sistema valida que todos los campos estén completos.
6. El sistema valida que el correo tenga formato válido.
7. El sistema verifica que el correo no esté ya registrado en la base de datos.
8. El sistema valida que la contraseña tenga al menos 8 caracteres.
9. El sistema verifica que la contraseña y su confirmación sean idénticas.
10. Si todas las validaciones son correctas, el sistema crea la cuenta cifrando la contraseña.
11. El sistema redirige al usuario a la página de inicio de sesión con un mensaje de confirmación.

**Respuesta del sistema**

- Registro exitoso: mensaje de confirmación y redirección al inicio de sesión.
- Correo ya registrado: mensaje de error indicando que ya existe una cuenta con ese correo.
- Contraseñas no coinciden: mensaje de error en el campo de confirmación.
- Campo vacío: el sistema resalta el campo incompleto e indica que es obligatorio.
- Contraseña menor a 8 caracteres: mensaje indicando el requisito mínimo.

---

#### RF-02 — Inicio de Sesión

**Descripción**

El sistema debe permitir que un usuario registrado pueda autenticarse ingresando sus credenciales para acceder a su cuenta y a todas las funcionalidades disponibles para clientes.

**Elementos de la página de inicio de sesión**

- Campo de texto para el **correo electrónico**.
- Campo de texto para la **contraseña**, con opción de mostrar u ocultar caracteres.
- Botón de acción **"Iniciar sesión"**.
- Enlace **"¿Olvidaste tu contraseña?"** que redirige al flujo de recuperación.
- Enlace hacia la página de **registro** para usuarios nuevos.

**Flujo de funcionamiento**

1. El usuario hace clic en "Iniciar sesión" desde el menú de navegación.
2. El sistema muestra el formulario de inicio de sesión.
3. El usuario ingresa su correo electrónico y contraseña.
4. El usuario hace clic en el botón "Iniciar sesión".
5. El sistema verifica que el correo exista en la base de datos.
6. El sistema compara la contraseña ingresada con la contraseña cifrada almacenada.
7. Si las credenciales son válidas, el sistema crea una sesión activa para el usuario.
8. El sistema redirige al usuario a la página de inicio mostrando su nombre en el menú.

**Respuesta del sistema**

- Credenciales correctas: sesión iniciada y redirección a la página principal.
- Credenciales incorrectas: mensaje de error genérico sin especificar cuál dato es incorrecto.
- Campo vacío: mensaje indicando que todos los campos son obligatorios.

---

#### RF-03 — Recuperación de Contraseña

**Descripción**

El sistema debe permitir que un usuario registrado que haya olvidado su contraseña pueda recuperar el acceso a su cuenta mediante verificación por correo electrónico.

**Elementos de la página de recuperación**

- Campo de texto para ingresar el **correo electrónico** asociado a la cuenta.
- Botón **"Enviar instrucciones"** para iniciar el proceso.
- Enlace de regreso al **inicio de sesión**.

**Flujo de funcionamiento**

1. El usuario hace clic en "¿Olvidaste tu contraseña?" en la página de inicio de sesión.
2. El sistema muestra el formulario de recuperación.
3. El usuario ingresa su correo y hace clic en "Enviar instrucciones".
4. El sistema verifica si el correo existe en la base de datos.
5. Si el correo existe, el sistema genera un enlace temporal con tiempo de expiración y lo envía al correo.
6. El usuario accede al correo y hace clic en el enlace de recuperación.
7. El sistema valida que el enlace no haya expirado y redirige al formulario de nueva contraseña.
8. El usuario ingresa y confirma la nueva contraseña.
9. El sistema actualiza la contraseña cifrada en la base de datos.

**Respuesta del sistema**

- Correo encontrado: mensaje indicando que se enviaron las instrucciones.
- Correo no encontrado: el sistema muestra el mismo mensaje de éxito por razones de seguridad.
- Enlace expirado: mensaje de error e invitación a solicitar uno nuevo.
- Contraseña actualizada: mensaje de confirmación y redirección al inicio de sesión.

---

#### RF-04 — Gestión del Perfil de Usuario

**Descripción**

El sistema debe permitir que cada usuario autenticado pueda consultar y actualizar su información personal, contraseña y preferencias desde una página de perfil.

**Elementos de la página de perfil**

- Sección de **información personal:**
  - Campo editable para el nombre completo.
  - Campo editable para el teléfono de contacto.
  - Correo electrónico visible pero no editable (es el identificador único de la cuenta).
  - Botón **"Guardar cambios"**.
- Sección de **cambio de contraseña:**
  - Campo para la contraseña actual.
  - Campo para la nueva contraseña.
  - Campo de confirmación de nueva contraseña.
  - Botón **"Cambiar contraseña"**.
- Sección de **preferencias personales:**
  - Selector de categorías favoritas (Sala, Comedor, Dormitorio, Oficina, etc.).
  - Selector de estilos preferidos (Moderno, Clásico, Minimalista, Rústico, etc.).
  - Selector de materiales preferidos (Madera, Metal, Tela, Cuero, etc.).
  - Botón **"Guardar preferencias"**.

**Flujo de funcionamiento**

1. El usuario autenticado hace clic en "Mi perfil" en el menú de navegación.
2. El sistema carga la página de perfil con la información actual precargada en los campos.
3. El usuario modifica los datos que desea actualizar.
4. El usuario hace clic en el botón correspondiente según la sección que modificó.
5. El sistema valida los datos y los actualiza en la base de datos.
6. El sistema muestra un mensaje de confirmación.

**Respuesta del sistema**

- Datos actualizados correctamente: mensaje de éxito confirmando los cambios.
- Contraseña actual incorrecta: mensaje de error indicando que la contraseña actual no es válida.
- Nueva contraseña no cumple requisitos: mensaje indicando el requisito mínimo de 8 caracteres.

---

## Catálogo de Productos

---

#### RF-05 — Menú de Navegación

**Descripción**

El sistema debe contar con un menú de navegación principal visible en todas las páginas del sitio web. El menú está ubicado en la parte superior de la pantalla y permite al usuario desplazarse entre las secciones del sistema. Su contenido varía según el tipo de usuario activo.

**Opciones del menú para visitantes (no autenticados)**

- **Inicio:** Redirige a la página principal del sistema donde se muestran productos destacados y categorías.
- **Catálogo:** Redirige a la página del catálogo completo de muebles disponibles.
- **Categorías:** Despliega un submenú con las categorías disponibles. Al hacer clic en una, el catálogo se filtra automáticamente por esa categoría.
- **Iniciar sesión:** Redirige a la página de inicio de sesión.
- **Registrarse:** Redirige al formulario de registro de nueva cuenta.

**Opciones del menú para clientes autenticados**

- **Inicio:** Redirige a la página principal.
- **Catálogo:** Redirige al catálogo completo de muebles.
- **Categorías:** Despliega el submenú de categorías con filtrado automático.
- **Recomendaciones:** Redirige a la página de productos recomendados personalizados para el usuario.
- **Carrito de compras:** Redirige a la página del carrito. Muestra un contador numérico con el total de artículos agregados.
- **Mis pedidos:** Redirige al historial de pedidos del usuario.
- **Mi perfil:** Redirige a la página de perfil para actualizar información y preferencias.
- **Cerrar sesión:** Termina la sesión activa y redirige al usuario a la página de inicio como visitante.

**Opciones adicionales del menú para administradores**

- **Panel de administración:** Acceso directo al panel de gestión de productos, categorías y pedidos.

**Flujo de funcionamiento**

1. El menú está visible en la parte superior de todas las páginas del sistema.
2. Al cargar cualquier página, el sistema detecta el tipo de usuario y muestra el menú correspondiente.
3. El usuario hace clic en cualquier opción del menú.
4. El sistema navega a la sección correspondiente manteniendo el menú visible en la nueva página.

---

#### RF-06 — Exploración del Catálogo de Muebles

**Descripción**

El sistema debe ofrecer una página de catálogo donde se muestren todos los muebles disponibles de forma organizada y visualmente atractiva, con herramientas de filtrado y búsqueda para facilitar el descubrimiento de productos.

**Elementos de la página de catálogo**

- **Barra de búsqueda:** Campo de texto donde el usuario escribe el nombre o palabra clave de un mueble y el sistema filtra los resultados en tiempo real.
- **Panel de filtros lateral:** Sección con opciones de filtrado:
  - Filtro por **categoría** (Sala, Comedor, Dormitorio, Oficina, etc.).
  - Filtro por **material** (Madera, Metal, Tela, Cuero, etc.).
  - Filtro por **estilo** (Moderno, Clásico, Minimalista, Rústico, etc.).
  - Filtro por **rango de precio** mediante un deslizador con valor mínimo y máximo.
- **Cuadrícula de productos:** Área central donde se muestran los muebles en tarjetas que contienen:
  - Imagen principal del mueble.
  - Nombre del producto.
  - Precio base.
  - Categoría del producto.
  - Botón **"Ver detalle"** para acceder a la página de detalle del producto.
  - Botón **"Agregar al carrito"** visible únicamente para usuarios autenticados.
- **Indicador de resultados:** Texto que muestra cuántos productos coinciden con los filtros aplicados (por ejemplo: "Mostrando 12 de 34 productos").
- **Paginación:** Sistema de paginación en la parte inferior para navegar entre páginas de resultados.

**Flujo de funcionamiento**

1. El usuario hace clic en "Catálogo" en el menú de navegación.
2. El sistema carga la página y muestra todos los productos disponibles ordenados por defecto.
3. El usuario puede escribir en la barra de búsqueda para filtrar por nombre o palabra clave.
4. El usuario puede seleccionar opciones en el panel de filtros lateral.
5. Al aplicar cualquier filtro, el sistema actualiza la cuadrícula de productos sin recargar la página.
6. El usuario hace clic en "Ver detalle" para acceder a la información completa de un producto.

**Respuesta del sistema**

- Con resultados: muestra las tarjetas correspondientes y actualiza el contador de resultados.
- Sin resultados: muestra el mensaje "No se encontraron productos con los criterios seleccionados" y sugiere limpiar los filtros.

---

#### RF-07 — Visualización del Detalle de un Producto

**Descripción**

El sistema debe contar con una página de detalle para cada mueble donde el usuario pueda ver toda la información relevante del producto antes de tomar una decisión de compra.

**Elementos de la página de detalle de producto**

- **Galería de imágenes:** Imagen principal en tamaño grande con miniaturas de vistas adicionales. Al hacer clic en una miniatura, la imagen principal cambia.
- **Nombre del producto:** Título del mueble en texto grande y visible.
- **Precio:** Precio del producto mostrado de manera destacada.
- **Categoría:** Etiqueta que indica la categoría del mueble.
- **Descripción completa:** Párrafo detallado describiendo el mueble, sus características y uso recomendado.
- **Especificaciones técnicas:** Tabla con las características del producto:
  - Dimensiones (alto, ancho, profundidad en cm).
  - Material principal.
  - Color disponible.
  - Peso aproximado.
- **Selector de cantidad:** Campo numérico para indicar cuántas unidades agregar al carrito.
- **Botón "Agregar al carrito":** Disponible únicamente para usuarios autenticados. Para visitantes se muestra el botón "Inicia sesión para comprar".
- **Sección de productos recomendados:** En la parte inferior se muestran entre 3 y 6 muebles relacionados con imagen, nombre y precio.

**Flujo de funcionamiento**

1. El usuario hace clic en "Ver detalle" desde el catálogo.
2. El sistema carga la página de detalle del producto seleccionado.
3. El usuario navega por la galería de imágenes haciendo clic en las miniaturas.
4. El usuario revisa la descripción, especificaciones y precio.
5. El usuario ajusta la cantidad y hace clic en "Agregar al carrito" (si está autenticado).
6. El sistema agrega el producto al carrito y muestra una notificación de confirmación.

---

## Sistema de Recomendación

---

#### RF-08 — Recomendaciones Personalizadas de Productos

**Descripción**

El sistema debe incluir un motor de recomendación que sugiera productos relevantes a los usuarios autenticados basándose en atributos similares a los productos que han visitado y en las preferencias registradas en su perfil. El motor opera bajo un enfoque de filtrado basado en atributos: analiza características como categoría, material, estilo y rango de precio para generar sugerencias.

**Elementos de la página de recomendaciones**

- **Encabezado personalizado:** Mensaje de bienvenida con el nombre del usuario (por ejemplo: "Recomendaciones para ti, Juan").
- **Sección de preferencias:** Formulario donde el usuario puede indicar o actualizar sus preferencias de estilo, material y categoría. Los cambios actualizan las recomendaciones en tiempo real.
- **Cuadrícula de productos recomendados:** Lista de muebles sugeridos en tarjetas con imagen, nombre, precio y botón "Ver detalle". Los productos se ordenan por relevancia según las preferencias del usuario.
- **Etiqueta de razón de recomendación:** Texto breve debajo de cada tarjeta indicando por qué el producto fue sugerido (por ejemplo: "Porque te interesó la categoría Sala" o "Similar al último producto que visitaste").

**Flujo de funcionamiento**

1. El usuario autenticado accede a "Recomendaciones" desde el menú de navegación.
2. El sistema consulta el historial de navegación y las preferencias del usuario.
3. El sistema aplica el algoritmo de recomendación basado en atributos y genera la lista de productos.
4. El sistema muestra los productos ordenados por relevancia.
5. El usuario puede hacer clic en cualquier producto para ver su detalle.
6. Si el usuario actualiza sus preferencias, el sistema regenera las recomendaciones automáticamente.

**Respuesta del sistema**

- Usuario con historial y preferencias: muestra productos que coinciden con sus atributos preferidos.
- Usuario nuevo sin historial: muestra los productos más populares o mejor valorados como recomendaciones iniciales.
- Usuario sin preferencias definidas: invita al usuario a completar sus preferencias para recibir mejores sugerencias.

---

## Carrito de Compras

---

#### RF-09 — Gestión del Carrito de Compras

**Descripción**

El sistema debe contar con un carrito de compras donde los usuarios autenticados puedan acumular, revisar y gestionar los productos que desean adquirir antes de proceder al pedido.

**Elementos de la página del carrito**

- **Lista de productos agregados:** Cada ítem del carrito se muestra en una fila que incluye:
  - Imagen en miniatura del producto.
  - Nombre del producto.
  - Precio unitario.
  - Campo editable de **cantidad** con botones para aumentar o disminuir.
  - Subtotal calculado automáticamente (precio unitario × cantidad).
  - Botón **"Eliminar"** para retirar el producto del carrito.
- **Resumen del pedido:** Panel con:
  - Total de productos en el carrito.
  - Precio subtotal (suma de todos los productos).
  - Total estimado.
- **Botón "Continuar comprando":** Redirige al catálogo.
- **Botón "Realizar pedido":** Inicia el proceso de confirmación del pedido.
- **Mensaje de carrito vacío:** Si no hay productos, muestra un mensaje amigable con acceso directo al catálogo.

**Flujo de funcionamiento**

1. El usuario autenticado hace clic en "Agregar al carrito" desde el detalle de un producto.
2. El sistema agrega el producto y actualiza el contador del carrito en el menú.
3. El usuario accede a la página del carrito desde el menú.
4. El usuario puede modificar cantidades o eliminar artículos.
5. El sistema actualiza automáticamente los subtotales y el total al modificar cualquier cantidad.
6. El usuario hace clic en "Realizar pedido" para iniciar el proceso de compra.

**Respuesta del sistema**

- Al agregar un producto: notificación emergente confirmando que el producto fue agregado al carrito.
- Al cambiar la cantidad: el subtotal y el total se actualizan inmediatamente sin recargar la página.
- Al eliminar un producto: el artículo se retira y el total se recalcula.
- Carrito vacío: mensaje indicando que el carrito está vacío con enlace al catálogo.

---

## Pedidos

---

#### RF-10 — Realización de Pedidos

**Descripción**

El sistema debe permitir que un usuario autenticado con productos en su carrito pueda formalizar un pedido de compra mediante un proceso guiado en pasos secuenciales.

**Elementos del proceso de pedido**

**Paso 1 — Revisión del pedido:**
- Lista final de productos con cantidades y subtotales.
- Total del pedido.
- Botón **"Continuar"** para avanzar.

**Paso 2 — Datos de entrega:**
- Campo de **nombre completo** del destinatario (precargado con el nombre del perfil).
- Campo de **dirección de entrega** (calle, número, barrio).
- Campo de **ciudad**.
- Campo de **teléfono de contacto**.
- Campo de **notas adicionales** (opcional).
- Botón **"Continuar"** para avanzar.

**Paso 3 — Confirmación:**
- Resumen completo del pedido con productos, cantidades, precios y datos de entrega.
- Botón **"Confirmar pedido"** para finalizar el proceso.
- Botón **"Volver"** para corregir datos anteriores.

**Flujo de funcionamiento**

1. El usuario hace clic en "Realizar pedido" desde la página del carrito.
2. El sistema muestra la revisión final del pedido.
3. El usuario avanza y completa los datos de entrega.
4. El usuario revisa el resumen final y hace clic en "Confirmar pedido".
5. El sistema registra el pedido en la base de datos con estado "Pendiente".
6. El sistema vacía el carrito del usuario.
7. El sistema muestra una página de confirmación con el número de pedido asignado.
8. El sistema envía un correo de confirmación al correo del usuario.

**Respuesta del sistema**

- Pedido registrado exitosamente: página de confirmación con el número de pedido y mensaje de agradecimiento.
- Campo de entrega vacío: el sistema resalta el campo y muestra el mensaje de campo obligatorio.

---

#### RF-11 — Historial de Pedidos del Cliente

**Descripción**

El sistema debe permitir que cada usuario autenticado pueda consultar un historial completo de todos los pedidos realizados desde su cuenta, con el estado actualizado de cada uno.

**Elementos de la página de historial de pedidos**

- **Encabezado:** Título "Mis pedidos".
- **Lista de pedidos:** Cada pedido se muestra como una fila en una tabla con:
  - Número único de pedido.
  - Fecha en que se realizó.
  - Total del pedido.
  - Estado actual (Pendiente, En proceso, Enviado, Entregado, Cancelado) como etiqueta de color.
  - Botón **"Ver detalle"**.
- **Detalle de pedido:** Al hacer clic en "Ver detalle":
  - Lista de productos incluidos con nombre, cantidad y subtotal.
  - Datos de entrega registrados.
  - Total del pedido.
  - Estado actual.
- **Mensaje de historial vacío:** Si el usuario no ha realizado pedidos, se muestra un mensaje amigable con enlace al catálogo.

**Flujo de funcionamiento**

1. El usuario autenticado hace clic en "Mis pedidos" en el menú.
2. El sistema carga la lista de pedidos ordenados por fecha, del más reciente al más antiguo.
3. El usuario hace clic en "Ver detalle" para ver la información completa de un pedido.
4. El usuario revisa el estado actualizado de cada pedido.

---

## Panel de Administración

---

#### RF-12 — Gestión de Productos (Administrador)

**Descripción**

El sistema debe incluir un panel de administración exclusivo para el administrador desde el cual pueda agregar, editar y eliminar muebles del catálogo. Este panel no es accesible para visitantes ni clientes.

**Elementos del panel de gestión de productos**

- **Tabla de productos:** Lista de todos los muebles con columnas para imagen, nombre, categoría, precio, estado y acciones (botones "Editar" y "Eliminar").
- **Botón "Agregar nuevo producto":** Abre el formulario de registro de nuevo mueble.
- **Barra de búsqueda:** Para buscar productos por nombre dentro del panel.
- **Filtro por categoría:** Para filtrar la tabla por categoría de producto.

**Formulario de creación y edición de producto**

- Campo de texto para el **nombre del producto**.
- Área de texto para la **descripción completa**.
- Selector de **categoría**.
- Campo numérico para el **precio base**.
- Selector de **material principal**.
- Selector de **estilo**.
- Campos de dimensiones: **alto, ancho y profundidad** en centímetros.
- Cargador de **imágenes** (permite subir múltiples imágenes).
- Selector de **estado** (Activo o Inactivo).
- Botón **"Guardar"** y botón **"Cancelar"**.

**Flujo de funcionamiento**

- **Agregar producto:** el administrador completa el formulario, sube imágenes y hace clic en "Guardar". El producto aparece de inmediato en el catálogo público.
- **Editar producto:** el administrador hace clic en "Editar", modifica los campos necesarios y guarda los cambios.
- **Eliminar producto:** el administrador hace clic en "Eliminar", el sistema solicita confirmación y al confirmar el producto se marca como inactivo y deja de aparecer en el catálogo.

---

#### RF-13 — Gestión de Categorías (Administrador)

**Descripción**

El sistema debe permitir al administrador crear, editar y eliminar las categorías bajo las cuales se clasifican los muebles en el catálogo.

**Elementos del panel de gestión de categorías**

- **Tabla de categorías:** Lista de todas las categorías con su nombre y el número de productos asociados.
- **Botón "Agregar categoría":** Abre el formulario para crear una nueva categoría.
- Botones de **"Editar"** y **"Eliminar"** junto a cada categoría.

**Formulario de categoría**

- Campo de texto para el **nombre de la categoría**.
- Campo opcional para una **descripción breve**.
- Cargador de **imagen representativa** de la categoría.
- Botón **"Guardar"** y botón **"Cancelar"**.

**Flujo de funcionamiento**

1. El administrador accede a la sección de categorías dentro del panel.
2. Puede crear una nueva categoría completando el formulario y guardando.
3. Puede editar una categoría existente modificando sus datos.
4. Puede eliminar una categoría; el sistema advierte si hay productos asociados antes de confirmar.

---

#### RF-14 — Gestión de Pedidos (Administrador)

**Descripción**

El sistema debe permitir al administrador revisar todos los pedidos realizados por los clientes y actualizar su estado según el proceso de atención y despacho.

**Elementos del panel de gestión de pedidos**

- **Tabla de pedidos:** Lista de todos los pedidos con columnas para número de pedido, nombre del cliente, fecha, total, estado y acciones.
- **Filtros:** Por estado del pedido y por rango de fechas.
- **Selector de estado:** Desplegable junto a cada pedido para cambiar su estado (Pendiente, En proceso, Enviado, Entregado, Cancelado).

**Detalle de un pedido**

Al hacer clic en "Ver detalle" el administrador puede ver:

- Información del cliente (nombre, correo, teléfono).
- Lista detallada de productos pedidos con cantidades y precios.
- Datos de entrega (dirección, ciudad, notas).
- Total del pedido.
- Historial de cambios de estado.

**Flujo de funcionamiento**

1. El administrador accede a la sección de pedidos del panel.
2. El sistema muestra todos los pedidos ordenados del más reciente al más antiguo.
3. El administrador filtra por estado para ver, por ejemplo, solo los pedidos pendientes.
4. El administrador consulta el detalle completo de cualquier pedido.
5. El administrador selecciona un nuevo estado en el selector desplegable.
6. El sistema actualiza el estado y el cliente puede verlo reflejado en su historial.

---

# Requerimientos No Funcionales

---

## Rendimiento

---

#### RNF-01 — Tiempo de respuesta del sistema

**Descripción**

El sistema debe responder a las solicitudes del usuario en un tiempo máximo de 3 segundos bajo condiciones de uso normal, garantizando una experiencia fluida sin esperas prolongadas.

**Criterios de cumplimiento**

- La carga de la página del catálogo no debe superar los 3 segundos con la lista de productos.
- La carga de la página de detalle de un producto no debe superar los 2 segundos.
- Las actualizaciones dinámicas (filtros del catálogo, actualización del carrito) deben ejecutarse en menos de 1 segundo.
- La consulta del historial de pedidos debe completarse en menos de 3 segundos.

---

#### RNF-02 — Optimización de carga de imágenes

**Descripción**

Las imágenes de los productos deben cargarse de manera optimizada para no afectar el rendimiento general del sistema ni generar tiempos de espera prolongados en el catálogo o en las páginas de detalle.

**Criterios de cumplimiento**

- Las imágenes deben estar comprimidas en un formato adecuado (JPEG, WebP o PNG optimizado) antes de ser almacenadas en el sistema.
- Las imágenes del catálogo deben utilizar carga diferida (lazy loading), es decir, solo se cargan cuando son visibles en la pantalla del usuario.
- La imagen principal de la página de detalle debe cargarse completamente en menos de 2 segundos bajo condiciones de red estándar.

---

#### RNF-03 — Disponibilidad del sistema

**Descripción**

El sistema debe estar disponible para su uso durante el horario normal de operación del proyecto, minimizando tiempos de inactividad no planificados.

**Criterios de cumplimiento**

- El sistema debe estar disponible al menos el 95% del tiempo durante el periodo de evaluación académica.
- Los mantenimientos planificados deben realizarse en horarios de baja demanda y con aviso previo.

---

## Usabilidad

---

#### RNF-04 — Interfaz intuitiva y fácil de navegar

**Descripción**

La interfaz del sistema debe ser intuitiva y fácil de usar para usuarios sin experiencia técnica, permitiendo que un usuario promedio pueda completar tareas principales (buscar un producto, agregarlo al carrito y realizar un pedido) sin necesitar instrucciones externas.

**Criterios de cumplimiento**

- Los botones de acción principales deben tener etiquetas claras y descriptivas (por ejemplo: "Agregar al carrito", "Realizar pedido", "Ver detalle").
- Los mensajes de error deben ser comprensibles y orientar al usuario sobre cómo corregir el problema.
- Los formularios deben validar los datos en tiempo real e indicar de manera clara qué campos son obligatorios.
- La jerarquía visual de las páginas debe facilitar la comprensión del contenido sin necesidad de instrucciones adicionales.

---

#### RNF-05 — Diseño adaptable (Responsive)

**Descripción**

El sistema debe ser completamente funcional y visualmente correcto en dispositivos con diferentes tamaños de pantalla, incluyendo computadores de escritorio, tabletas y teléfonos móviles.

**Criterios de cumplimiento**

- El diseño debe adaptarse correctamente a pantallas desde 320 px de ancho (móviles pequeños) hasta pantallas de escritorio de 1920 px.
- En dispositivos móviles, el menú de navegación debe adaptarse a un formato de menú colapsable (hamburguesa).
- Las tarjetas de productos del catálogo deben reorganizarse automáticamente según el tamaño de pantalla disponible.
- Los formularios de registro, inicio de sesión y pedido deben ser completamente usables desde un teléfono móvil sin necesidad de hacer zoom.

---

#### RNF-06 — Retroalimentación visual ante acciones del usuario

**Descripción**

El sistema debe proporcionar retroalimentación visual inmediata ante cada acción relevante que realice el usuario, de modo que siempre sepa qué está ocurriendo en el sistema.

**Criterios de cumplimiento**

- Al hacer clic en el botón "Agregar al carrito", el sistema debe mostrar una notificación emergente de confirmación.
- Al enviar cualquier formulario, el sistema debe mostrar un indicador de carga mientras procesa la solicitud.
- Al aplicar filtros en el catálogo, el sistema debe mostrar un indicador de actualización mientras genera los resultados.
- Los mensajes de éxito y error deben ser claramente diferenciados visualmente (por ejemplo: verde para éxito, rojo para error).
- Al cambiar la cantidad en el carrito, el sistema debe actualizar el subtotal y el total de manera inmediata y visible.

---

## Seguridad

---

#### RNF-07 — Cifrado de contraseñas

**Descripción**

Las contraseñas de los usuarios deben almacenarse de forma segura en la base de datos utilizando algoritmos de cifrado criptográfico, nunca en texto plano.

**Criterios de cumplimiento**

- Las contraseñas deben ser cifradas usando un algoritmo de hashing seguro (como bcrypt) antes de ser almacenadas.
- El sistema nunca debe mostrar, registrar ni transmitir contraseñas en texto plano en ningún punto del proceso.
- Ante un proceso de recuperación de contraseña, el sistema debe generar una nueva contraseña o un enlace seguro, nunca revelar la contraseña original.

---

#### RNF-08 — Control de acceso por roles

**Descripción**

El sistema debe implementar un control de acceso basado en roles que garantice que cada tipo de usuario solo pueda acceder a las funcionalidades y páginas correspondientes a su nivel de permisos.

**Criterios de cumplimiento**

- El panel de administración debe ser accesible únicamente para usuarios con rol de administrador.
- Un visitante no autenticado no debe poder acceder a páginas protegidas como el carrito, el historial de pedidos o el perfil. Si intenta hacerlo, el sistema debe redirigirlo a la página de inicio de sesión.
- Un cliente registrado no debe poder acceder al panel de administración. Si intenta hacerlo directamente mediante la URL, el sistema debe mostrar un mensaje de acceso denegado y redirigirlo.
- Los roles deben verificarse en el servidor (backend) en cada solicitud a rutas protegidas, no solo en el frontend.

---

#### RNF-09 — Prevención de vulnerabilidades comunes

**Descripción**

El sistema debe implementar medidas de protección contra las vulnerabilidades de seguridad web más comunes para proteger los datos de los usuarios y la integridad del sistema.

**Criterios de cumplimiento**

- El sistema debe usar consultas parametrizadas o un ORM en todas las interacciones con la base de datos para prevenir ataques de inyección SQL.
- El sistema debe sanitizar y escapar todos los datos ingresados por el usuario antes de mostrarlos en pantalla para prevenir ataques de Cross-Site Scripting (XSS).
- El sistema debe implementar tokens de protección CSRF en todos los formularios que realicen operaciones de escritura (registro, inicio de sesión, pedidos, etc.).
- Las comunicaciones entre el cliente y el servidor deben realizarse a través de HTTPS.

---

#### RNF-10 — Protección de datos personales

**Descripción**

El sistema debe garantizar la protección de los datos personales de los usuarios, limitando el acceso a dicha información únicamente a los actores que la necesiten.

**Criterios de cumplimiento**

- Los datos personales de un cliente (nombre, correo, dirección, teléfono) solo deben ser visibles por el propio cliente y por el administrador en el contexto de gestión de pedidos.
- El sistema no debe exponer datos sensibles de usuarios en respuestas de la API que no lo requieran.
- Las sesiones de usuario deben tener un tiempo de expiración definido por inactividad.

---

## Compatibilidad

---

#### RNF-11 — Compatibilidad con navegadores modernos

**Descripción**

El sistema debe funcionar correctamente en los navegadores web modernos más utilizados, sin requerir configuraciones especiales por parte del usuario.

**Criterios de cumplimiento**

- El sistema debe funcionar correctamente en las versiones actuales de Google Chrome, Mozilla Firefox, Microsoft Edge y Safari.
- Todas las funcionalidades del sistema (catálogo, filtros, carrito, pedidos, panel de administración) deben estar disponibles en cualquiera de los navegadores mencionados.
- El diseño y los estilos visuales deben ser consistentes en todos los navegadores soportados.

---

#### RNF-12 — Compatibilidad con dispositivos móviles y de escritorio

**Descripción**

El sistema debe ser completamente funcional tanto en dispositivos móviles como en computadores de escritorio y tabletas, garantizando una experiencia de uso adecuada en todos ellos.

**Criterios de cumplimiento**

- El sistema debe funcionar sin errores en dispositivos móviles con sistemas operativos Android e iOS usando sus respectivos navegadores predeterminados.
- Los elementos interactivos (botones, campos de formulario, selectores) deben tener un tamaño mínimo táctil adecuado en pantallas móviles.
- El sistema no debe requerir la instalación de ningún plugin, extensión ni software adicional para funcionar.

---

## Escalabilidad y Mantenibilidad

---

#### RNF-13 — Arquitectura escalable por módulos

**Descripción**

La arquitectura del sistema debe estar diseñada de forma modular, permitiendo la incorporación de nuevas funcionalidades o la extensión de las existentes sin necesidad de rediseñar el sistema completo.

**Criterios de cumplimiento**

- El sistema debe estar organizado en capas independientes (presentación, lógica de negocio y datos) con responsabilidades claramente definidas.
- La adición de una nueva categoría de muebles, un nuevo filtro en el catálogo o una nueva sección en el panel de administración no debe requerir modificaciones estructurales en otras partes del sistema.
- El código del sistema debe estar organizado en módulos o componentes independientes, cada uno con una responsabilidad única y bien definida.

---

#### RNF-14 — Código mantenible y documentado

**Descripción**

El código fuente del sistema debe ser legible, organizado y acompañado de documentación básica que facilite su comprensión y mantenimiento futuro por parte de otros desarrolladores.

**Criterios de cumplimiento**

- El código debe seguir convenciones de nomenclatura consistentes para variables, funciones y clases.
- Las funciones y módulos principales deben incluir comentarios que expliquen su propósito y parámetros.
- El repositorio del proyecto debe incluir un archivo README con instrucciones para instalar, configurar y ejecutar el sistema localmente.
- La estructura de carpetas del proyecto debe ser clara y organizada por módulos o capas funcionales.
```
