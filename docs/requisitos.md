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

