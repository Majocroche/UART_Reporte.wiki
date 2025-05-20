### Conlusiones
---

**Elementos importantes:**
* Uno de los puntos más importantes para obtener los resultados de la práctica es que el _Baud rate_ de ambas tarjetas sea el mismo, de lo contrario no podrían comunicarse.
* Otro de los puntos más relevantes es el uso de Serial.println() en el programa de Arduino, el cual asegura que cada mensaje termine con un salto de línea, permitiendo que el readline() en el código de Python lea los datos completos de forma ordenada.
* De igual manera, otro punto relevante es el control del flujo con delays. Los delays de 5 segundos entre mensajes evita que se saturen las señales de transmisión y recepción, lo que da tiempo a la Raspberry de procesar cada mensaje.

---

¿Qué se podría hacer para modificar los resultados?
* Se podría cambiar la velocidad de transmisión con el fin de que los mensajes se envíen de manera más rápida. Esto nos permitirá definir el mejor Baud Rate para la práctica y ver cuál velocidad de transmisión afecta el rendimiento y la confiabilidad de la comunicación.
* 


