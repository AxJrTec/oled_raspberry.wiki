#Python 3

Importamos todas las librerías a usar en nuestro proyecto:
- ***from board import SCL, SDA:*** Importa los pines SCL y SDA, que son esenciales para la comunicación I2C.
- ***import busio:*** Permite crear una interfaz de comunicación I2C con la Raspberry Pi.
- ***from PIL import Image, ImageDraw, ImageFont:*** Importa funciones de la biblioteca Pillow para manipulación de imágenes y textos.
- ***import adafruit_ssd1306:*** Importa la librería para controlar pantallas OLED con el chip SSD1306.
- ***import time:*** Permite agregar pausas en la ejecución del código.

```python3
from board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
import time
```

Inicializamos la pantalla oled con **busio.I2C()**, con **adafruit_ssd1306.SSD1306_I2C()** creamos un objeto en la pantalla, definiendo una resolución de 128x64 pixeles. Luego con **disp.fill(0)** borramos la pantalla y aplicamos los cambios con **disp.show()**.

```python3
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
disp.fill(0)
disp.show()
```

Para una mayor comodidad se guarda el ancho y alto de la pantalla oled.

```python3
width = disp.width
height = disp.height
```

Creamos una función donde irá nuestro código principal. En un inicio creamos una imagen con el tamaño de nuestra pantalla oled con la función **Image.new()**, luego preparamos un objeto draw para dibujar en la imagen creada con **ImageDraw.Draw(image)** y definimos una fuente predeterminada con **ImageFont.load_default()**.

```python3
def mensajes():
    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
```


    draw.rectangle((1, 1, width-1, height-1), outline=255, fill=0)


    inicio_X = 5
    inicio_Y = 2
    draw.text((inicio_X, inicio_Y+3), 'Integrantes:', font=font, fill=255)
    draw.text((inicio_X, inicio_Y+13), 'Javier Rosas', font=font, fill=255)
    draw.text((inicio_X, inicio_Y+23), 'A01738607', font=font, fill=255)
    draw.text((inicio_X, inicio_Y+33), 'Elian Cantalapiedra', font=font, fill=255)
    draw.text((inicio_X, inicio_Y+43), 'A01738462', font=font, fill=255)

    disp.image(image)
    disp.show()
    time.sleep(5)

    disp.fill(0)
    disp.show()

    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    mensaje = ""
    while True:
        mensaje = str(input("Escribe un mensaje para mostrar en la Raspberry: "))
        if len(mensaje) <= 50:
            break
    draw.text((inicio_X, inicio_Y+1), mensaje, font=font, fill=255)
    disp.image(image)
    disp.show()

mensajes()