### Metodología

Para esta práctica primero se hizo el código que el Arduino UNO le mandará a la Raspberry por comunicación UART.

Primero es necesario definir la velocidad a la que se comunicarán las dos tarjetas:

```arduino
void setup() {
  Serial.begin(9600);
}
```

Después escribimos los mensajes que queremos que la Raspberry imprima en la terminal:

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

### Resultados