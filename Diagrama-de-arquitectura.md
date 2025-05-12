![image](https://github.com/user-attachments/assets/cb04a57a-bdc8-4ded-bd12-1032e03c9fc3)

El diagrama de arquitectura ofrece una vista de alto nivel del sistema, enfocándose en los componentes y sus responsabilidades. Está dividido en tres bloques principales: el cliente productor, el middleware de mensajería (RabbitMQ) y el cliente consumidor. El productor envía productos como mensajes al broker RabbitMQ, que los enruta a una cola específica. Luego, el consumidor recupera esos mensajes desde la cola para su procesamiento. Este diagrama es clave para visualizar la lógica general del flujo de información en el sistema y cómo se desacoplan los módulos mediante mensajería asincrónica.

