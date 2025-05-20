## Comunicación entre Arduino UNO y Raspberry


---
**Objetivo:** Mandar un mensaje a partir de un Arduino UNO y que se imprima en la terminal de una Raspberry Pi.

### Metodología

---
* **Entradas:** Código del Arduino UNO.
* **Salidas:** Impresión en la terminal de la Raspberry Pi.

* **Condiciones de operación:** 

    * Comunicación estable entre ambas tarjetas por medio de cable USB.
    * Baud rate (velocidades de transmisión de datos) iguales en ambas tarjetas. 


## Arduino UNO


---
Primero es necesario definir la velocidad de transmisión de datos a la que se comunicará la tarjeta:

```arduino
void setup() {
  Serial.begin(9600);
}
```

Después definimos en el bucle del Arduino UNO los mensajes que queremos que la Raspberry Pi imprima en la terminal:

```arduino
void loop() {
  Serial.println("Hola");
  delay(5000);
  Serial.println("Somos:");
  delay(5000);
  Serial.println("MácBet");
  delay(5000);
  Serial.println("A01735082");
  delay(5000);
  Serial.println("Majo");
  delay(5000);
  Serial.println("A01734561");
  delay(5000);
  Serial.println("Xime");
  delay(5000);

}
```
Una vez con el código hecho, se conecta el Arduino UNO con la Raspberry Pi por medio del puerto USB, utilizando la comunicación UART.

## Raspberry Pi


---
En la Raspberry Pi se usa el siguiente código, en el que primero se define la velocidad de transmisión de datos, que debe ser la misma que la del Arduino UNO (9600):
```python
import serial
if __name__ == '__main__':
    ser = serial.Serial('/dev/ttyACM0', 9600, timeout=1)
    ser.reset_input_buffer()
    while True:
        if ser.in_waiting > 0:
            line = ser.readline().decode('utf-8').rstrip()
            print(line)
```
Este código decodifica lo que recibe del Arduino UNO y lo imprime en la terminal (Raspberry Pi).

### Resultados

---
Lo que pudimos observar en la terminal fue lo siguiente:

<img src="https://github.com/user-attachments/assets/b89fdaa1-b25a-4308-9ad7-aa67470d1e44" width="200">