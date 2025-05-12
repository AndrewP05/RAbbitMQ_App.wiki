# SISTEMA DE PROCESAMIENTO DE ÓRDENES, COMPRAS Y NOTIFICACIONES ASÍNCRONAS CON JAVA Y RABBITMQ

## Resumen del Proyecto

Esta aplicación demuestra un flujo de publicación/suscripción (pub/sub) con RabbitMQ y una interfaz Swing en Java:

- **Productor** publica productos y ofertas.  
- **Consumidores** reciben productos, ofertas y actualizaciones de stock.  
- Se mantiene un catálogo compartido y stock sincronizado entre instancias.  

---

## Herramientas 
| Requerimientos | Versión |
| ------------- | ------------- |
| JDK | 17 o superior |
| Apache Kafka | 4.0.0 o superior |

## **Integrantes**   
- **Andres Santiago Puentes Munevar**  

### **Profesor:**  
**Giovanny Alexander Briceño Riveros**  

📍 **Bogotá, 2025**  

---  

## Arquitectura y Patrones de Mensajería

| Componente        | Exchange           | Tipo   | Routing Key      |
| ----------------- | ------------------ | ------ | ---------------- |
| Productos         | `productos_fanout` | FANOUT | (vacío)          |
| Ofertas           | `ofertas_fanout`   | FANOUT | (vacío)          |
| Compras (Backend) | `compra_directa`   | DIRECT | `compra`         |
| Stock update      | `stock_topic`      | TOPIC  | `stock.{nombre}` |

- **Fanout**: difusión total a todas las colas enlazadas. Ideal para productos y ofertas.  
- **Direct**: se envían mensajes a una cola específica. Usado para pedidos, sin exponer datos a otros consumidores.  
- **Topic**: filtrado por patrones de routing key, empleado para propagar sólo actualizaciones de stock.  

---

## Estructura del Código
![image](https://github.com/user-attachments/assets/91de3290-2c60-43ef-98fd-53192f79b996)
* **EcommerceProducer.java:** UI Swing para crear productos y ofertas. Se conecta a RabbitMQ y publica en los exchanges correspondientes.
* **EcommerceConsumer.java:** UI Swing para listar productos, mostrar ofertas, procesar compras y recibir actualizaciones de stock.

## Productor (Producer)

### 1. Setup RabbitMQ:
![image](https://github.com/user-attachments/assets/bf4b64f7-2034-49df-9024-4fa92f5114bb)
### 2. Publicar Producto:
![image](https://github.com/user-attachments/assets/4fecea48-74c9-4ad2-858c-f0229e9198b2)
### 3. Publicar Oferta:
![image](https://github.com/user-attachments/assets/83ead05f-b397-447a-bcfa-83c54aab6c15)

## Consumidor (Consumer)
### 1. Setup RabbitMQ:
![image](https://github.com/user-attachments/assets/e0df9a5a-533e-4d89-a866-fa92c6793891)
### 2. Consumidores:
* Productos: consume desde queueProductos, llama a procesarNuevoProducto().




* Ofertas: consume desde queueOffers, muestra en UI.
* Stock: consume desde queueStock, actualiza stockActual y refresca UI.

## Sincronización de Stock
Al realizar una compra:

1. Publicar orden en compra_directa (DIRECT) al backend.

2. Calcular nuevo stock local y publicar un mensaje de stock:

![image](https://github.com/user-attachments/assets/f6735b24-9c6f-49da-bcae-d4eeb0571ec6)

3. Todos los consumidores suscritos a **stock_topic** reciben la actualización y ajustan su UI.

## Interfaz de Usuario (UI)
* **Producer:** formulario para datos de producto, sección de ofertas, log de envíos.
* **Consumer:** lista de productos, detalles dinámicos, dropdown de cantidad, sección de ofertas y log.

## Ejecutar la Aplicación
* Compilar
`javac -cp rabbitmq-client.jar:. src/co/AndrewP05/*.java`
* Correr Producer
`ing java -cp rabbitmq-client.jar:. co.AndrewP05.EcommerceProducer`
* Correr Consumer
`ing java -cp rabbitmq-client.jar:. co.AndrewP05.EcommerceConsumer`
