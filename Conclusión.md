# Conclusión

En el mundo existen una gran variedad de sistemas embebidos, sistemas que permite una comunicación entre dispositivos por distintos protocolos de comunicación. La Raspberry Pi 4 con el uso de la pantalla oled de 128x64 pixeles nos ha permitido explorar uno de esos protocolos de comunicación, la I2C.

El protocolo I2C consta de dos líneas para la comunicación, SDA (Serial Data Line) y SCL (Serial Clock Line). La primera línea transporta los datos entre el maestro y esclavo mientras que la segunda lleva la señal de reloj generada por el maestro para así sincronizar la transmisión de los datos.

Nosotros con la Raspberry, obtuvimos una correcta transmisión de datos entre la Raspberry y la pantalla oled, con tiempos de respuesta adecuados y sin corrupción de la información demostrando la eficiencia de este protocolo de comunicación. Por lo que proponemos algunas mejoras a futuro:
- Añadir otros dispositivos a la raspberry que también funcionen por I2C como sensores para que se procese la información y se muestre en la pantalla oled.
- Generar efectos visuales en la pantalla oled como animaciones que se muestren a la par del texto.
- Optimizar la entrada del usuario para que el texto se valide con mayor flexibilidad.

Aun así, este protocolo de comunicación tiene algunas deficiencias, uno de ellos es que los dispositivos ya tienen una dirección definida por el fabricante y no puede ser modificada, entonces al querer conectar varios dispositivos como varias pantallas oled tendríamos que escoger modelos provenientes de distintos fabricantes, porque en todo caso estaríamos mostrando el mismo mensaje en todas.