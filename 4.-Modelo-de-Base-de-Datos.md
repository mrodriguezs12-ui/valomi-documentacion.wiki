## Entidades Principales

- Usuarios
- Productos
- Componentes
- Materiales
- Configuraciones
- Cotizaciones
- Pedidos

## Relaciones Clave

- Usuario → Configuración (1:N)
- Producto → Componentes (1:N)
- Configuración → Componentes (N:M)
- Usuario → Cotización (1:N)

## Justificación
El modelo relacional garantiza integridad referencial, escalabilidad y almacenamiento estructurado.