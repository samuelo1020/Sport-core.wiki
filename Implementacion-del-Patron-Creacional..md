# Implementación del Patrón Creacional – SportCore

## 📌 Contexto

En el sistema SportCore, el proceso de creación de un Pedido implica múltiples pasos:

- Asociar un cliente
- Agregar múltiples productos
- Crear detalles de pedido
- Validar que el pedido tenga al menos un producto
- Calcular el total
- Confirmar el pedido

Debido a esta complejidad, se decidió implementar el patrón creacional **Builder** para encapsular la construcción del objeto Pedido.

---

## 🎯 Objetivo del Patrón

Separar la lógica de construcción del objeto Pedido del flujo de la Vista y del Servicio, garantizando:

- Bajo acoplamiento
- Mayor mantenibilidad
- Construcción paso a paso
- Validación antes de persistencia

---

## 🏗 Arquitectura Aplicada

El flujo de interacción entre componentes es el siguiente:

1. La Vista recibe la solicitud HTTP.
2. La Vista delega el procesamiento al PedidoService.
3. El Servicio utiliza el PedidoBuilder para construir el objeto Pedido.
4. El Builder crea el Pedido de manera controlada y lo persiste solo cuando es válido.

---

## Diagrama de Interacción

```mermaid
flowchart TD
    V[ProcesarPedidoView<br/>Capa de Interfaz]
    S[PedidoService<br/>Capa de Aplicación]
    B[PedidoBuilder<br/>Patrón Creacional]
    P[Pedido<br/>Entidad de Dominio]

    V --> S
    S --> B
    B --> P
