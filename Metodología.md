## Metodología
La solución propuesta a este proyecto utiliza python junto con librerías específicas para comunicación i2c y para control de la pantalla oled SSD1306.

### Proceso de solución
* Conexión de pantalla con Raspberry pi mediante pines GPIO
* Verificar la conexión de la pantalla a i2c por medio de terminal
* Realizar programa que muestre los nombre de los integrantes del equipo en pantalla
* Comprobar que se muestren los datos correctamnete
* Realizar el programa en python que tome datos de entrada desde terminal y posteriormente los muestre en pantalla 

## Conexión de Hardware
Conexión correcta entre los pines I2C (SDA y SCL) y los pines GPIO:

SDA: GPIO2 (Pin 3)

SCL: GPIO3 (Pin 5)

VCC: 3.3V (Pin 1)

GND: GND (Pin 6)

## Software
Librerías instaladas:
* pip3 install adafruit-circuitpython-ssd1306 
* sudo apt-get install python3-pil
* i2c habilitado desde raspi-config

## Limitaciones:
* El texto se limita a 50 caracteres para evitar desbordes en pantalla.
* El pequeño tamaño de la pantalla limita el tamaño del texto en pantalla.

