### Metodología

Para esta práctica primero se hizo el código que el Arduino UNO le mandará a la Raspberry por comunicación UART.

Primero es necesario definir la velocidad a la que se comunicarán las dos tarjetas:

```arduino
void setup() {
  Serial.begin(9600);
}
```