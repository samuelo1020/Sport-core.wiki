📘 Wiki – SportCore

Copia TODO lo siguiente en tu Wiki:

🏆 SportCore – Arquitectura de Software
1. Business Case
📌 Nombre del proyecto

SportCore

🎯 Nicho de mercado

SportCore es un marketplace especializado en productos deportivos enfocados en fútbol y entrenamiento funcional, dirigido a personas que practican deporte de manera amateur y semiprofesional.

El proyecto evita ser una tienda genérica y se centra en un nicho con necesidades específicas: disponibilidad real, stock actualizado y compra confiable.

2. Propuesta de Valor
Problema identificado

Los deportistas suelen tener dificultades para:

Encontrar productos específicos para su disciplina

Verificar disponibilidad real

Comprar con confianza

Gestionar pedidos de forma clara

Solución

SportCore centraliza:

Consulta de productos

Verificación de inventario en tiempo real

Procesamiento seguro de pago

Confirmación automática de pedido

3. Flujo Transaccional

El sistema implementa un flujo completo:

Identificación del cliente

Selección de productos

Verificación de inventario

Construcción del pedido

Cálculo del total

Procesamiento del pago

Confirmación del pedido

Esto garantiza una lógica de negocio suficientemente compleja para el desarrollo del semestre.

🧩 4. Modelo de Dominio
Entidades Core

Cliente

Producto

Categoria

Inventario

Pedido

DetallePedido

Relaciones

Un Cliente puede tener muchos Pedidos (1:N)

Un Pedido contiene muchos DetallePedido (1:N)

Un Producto pertenece a una Categoria (N:1)

Un Producto tiene un Inventario (1:1)

Responsabilidades del Dominio
Pedido

calcular_total()

confirmar_pedido()

Inventario

verificar_stock(producto, cantidad)

🏗 5. Arquitectura del Sistema

El proyecto está organizado en capas:

sportcore_app
│
├── application   → Service Layer
├── domain        → Lógica del dominio (Builder)
├── infra         → Implementaciones técnicas (Factory y pagos)
├── models.py     → Entidades persistentes
├── views.py      → Punto de entrada HTTP

🧠 6. Patrones de Diseño Implementados
✅ Service Layer

Encapsula la lógica de negocio en PedidoService.

La vista no contiene reglas de negocio.

✅ Builder Pattern

PedidoBuilder construye el pedido paso a paso y valida que tenga productos antes de persistirlo.

Permite separar la construcción del objeto complejo del flujo principal.

✅ Factory Pattern

PagoFactory decide dinámicamente qué implementación de pago usar:

PagoReal

PagoMock

Esto desacopla el dominio de detalles técnicos.

🔄 7. Strangler Test

El sistema está diseñado con modularidad inicial:

Módulo de Ventas

Cliente

Pedido

DetallePedido

Pago

Módulo de Logística

Producto

Inventario

Esto permite que en el futuro el módulo de pagos o inventario pueda migrarse a microservicios sin afectar el núcleo del sistema.

No existe una "God Class".
Cada entidad tiene responsabilidades bien definidas.

🚀 8. Cómo ejecutar el proyecto
python -m venv venv
venv\Scripts\activate
pip install django
python manage.py migrate
python manage.py runserver


Luego acceder a:

http://127.0.0.1:8000/admin/

🏁 9. Conclusión

SportCore implementa una arquitectura modular basada en principios de bajo acoplamiento y alta cohesión.

El sistema demuestra:

Separación clara de responsabilidades

Uso correcto de patrones de diseño

Dominio rico

Escalabilidad futura