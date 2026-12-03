# Requisitos · PizzaYa

## 1. Roles

| Rol | Quién es | Qué necesita conseguir |
|---|---|---|
| Visitante | Persona que entra sin cuenta | Consultar la carta y los precios de las pizzas. |
| Cliente | Persona registrada que quiere realizar un pedido | Elegir pizzas, confirmar el pedido y consultar su estado. |
| Personal de cocina | Trabajador de la pizzería que prepara los pedidos | Consultar los pedidos pendientes y actualizar su estado. |
| Administrador | Responsable de la pizzería | Mantener la carta, los precios y la disponibilidad de los productos. |

## 2. Requisitos funcionales

| ID | El sistema permite… | Rol | Prioridad |
|---|---|---|---|
| RF-01 | Consultar la carta de pizzas con sus ingredientes y precios. | Visitante | M |
| RF-02 | Registrarse con una cuenta de cliente. | Visitante | M |
| RF-03 | Iniciar sesión con las credenciales de la cuenta. | Cliente | M |
| RF-04 | Añadir pizzas al carrito y seleccionar su cantidad. | Cliente | M |
| RF-05 | Modificar las cantidades o eliminar productos del carrito. | Cliente | M |
| RF-06 | Confirmar un pedido mostrando su precio total y modalidad de recogida o entrega. | Cliente | M |
| RF-07 | Consultar el estado de los pedidos propios. | Cliente | S |
| RF-08 | Consultar los pedidos pendientes de preparación. | Personal de cocina | M |
| RF-09 | Actualizar el estado de un pedido a en preparación, listo o entregado. | Personal de cocina | M |
| RF-10 | Añadir nuevas pizzas a la carta indicando nombre, ingredientes y precio. | Administrador | M |
| RF-11 | Modificar el precio o la disponibilidad de una pizza existente. | Administrador | S |

Prioridades provisionales (MoSCoW): M = imprescindible; S = importante; C = deseable; W = fuera del alcance actual. Se revisarán en la sesión 04.

## 3. Requisitos no funcionales

| ID | Tipo | Requisito medible | ¿Cómo lo compruebo? |
|---|---|---|---|
| RNF-01 | Usabilidad | Un cliente con sesión iniciada puede confirmar un pedido de una pizza en un máximo de 5 pasos desde la carta. | Realizar un pedido de prueba y contar las acciones necesarias. |
| RNF-02 | Responsive | La carta y el carrito se pueden utilizar a 360 px de ancho sin desplazamiento horizontal ni botones cortados. | Simular una pantalla de 360 px en DevTools y recorrer las dos pantallas. |
| RNF-03 | Rendimiento | La carta muestra su contenido principal (LCP) en un máximo de 3 segundos en cada una de tres pruebas de Lighthouse en modo móvil con caché fría. | Ejecutar tres pruebas con la misma configuración móvil y anotar el LCP de cada una. |
| RNF-04 | Seguridad | Un cliente no puede consultar pedidos de otros clientes ni acceder a la administración; los intentos reciben una denegación de acceso. | Probar con dos cuentas de cliente, acceder a un pedido ajeno y a una ruta de administración y comprobar la denegación. |
| RNF-05 | Compatibilidad | Consultar la carta, añadir una pizza al carrito y confirmar un pedido funciona en Chrome, Firefox y Edge. | Ejecutar los tres recorridos en los tres navegadores y registrar si se completan sin errores. |
| RNF-06 | Accesibilidad | Todas las imágenes informativas de la carta tienen texto alternativo descriptivo, y los controles del carrito son accesibles con el teclado. | Revisar los atributos alt y recorrer los controles con Tab, Enter y Espacio. |
