# TRABAJO PRÁCTICO COMPLETO – Sistema de Comercio Electrónico (E-Commerce)

## 1. Enunciado General
Una empresa desea desarrollar un sistema de comercio electrónico para la venta de productos tecnológicos. El nuevo sistema debe permitir la venta online, gestión del catálogo, control de stock, administración de órdenes y pago mediante una pasarela externa.

La empresa requiere que analicen, modelen y documenten el sistema mediante diagramas UML y un breve informe teórico.
## 2. Requerimientos del Sistema
### 2.1 Requerimientos Funcionales
1. Registro e inicio de sesión de clientes.
2. Búsqueda y visualización de productos.
3. Gestión del carrito:
   Agregar producto
   Modificar cantidad
   Eliminar producto

4. Proceso de compra con confirmación de orden.
5. Pago mediante una pasarela externa.
6. Envío de notificación por correo.
7. Panel administrador para:
    ABM de productos
   Consultas de ventas

### 2.2 Requerimientos No Funcionales
1. Arquitectura en capas (presentación, negocio, datos).
2. Base de datos relacional.
3. Seguridad de contraseñas.
4. Disponibilidad 24/7.
5. Integración con pasarela de pagos (API REST).

## 3. Actividades del Trabajo Práctico
**Entregar:**
1.  Diagrama de Casos de Uso `Incluyendo actores: Cliente, Administrador, Pasarela de Pago.`
2.  Diagrama de Clases `Con clases principales: Cliente, Producto, Carrito, ItemCarrito, Orden, Pago.`
3.  Diagrama de Secuencia `Caso obligatorio: Realizar compra.`
4.  Diagrama de Componentes `Arquitectura de alto nivel (frontend, backend, base de datos, pasarela de pagos).`
5.  Diagrama de Despliegue `Navegador → Servidor Web → Servidor Backend → Base de Datos.`
6.  Informe Teórico `Incluye respuestas a preguntas teóricas (ver sección 4).`

## 4. Preguntas Teóricas para Responder en el Informe
**Parte 1** `sobre los diagramas uml`
¿Qué es UML y para qué se utiliza?
¿Cuál es la diferencia entre un diagrama estructural y uno dinámico?
Explicar la diferencia entre: Caso de uso, Actor, Escenario
¿Por qué un sistema puede tener relaciones de agregación y composición? Dar ejemplos.
¿Qué diferencia existe entre un diagrama de componentes y uno de despliegue?
¿Por qué los diagramas de secuencia son útiles para detectar fallas en el diseño?
**Parte 2** `sobre SDLC`
Describir las fases principales del modelo en cascada.
Comparar los modelos: Cascada vs. Incremental vs. Ágil.
¿Qué artefactos se generan en la fase de análisis?
¿Qué es la trazabilidad de requerimientos?
¿Por qué es importante la validación de requerimientos antes del diseño?
