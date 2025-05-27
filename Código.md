# Python 3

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

Creamos una función donde irá nuestro código principal. En un inicio creamos una imagen con el tamaño de nuestra pantalla oled con la función **Image.new()**, luego preparamos un objeto draw para dibujar en la imagen creada con **ImageDraw.Draw()** y definimos una fuente predeterminada con **ImageFont.load_default()**. Por ultimo se dibuja un rectángulo que enmarca el contenido con **draw.rectangle()**.

```python3
def mensajes():
    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    draw.rectangle((1, 1, width-1, height-1), outline=255, fill=0)
```

Creamos 2 variables, una para el eje "x" y otra para el eje "y" donde se definirá a partir de que pixeles se empezará a escribir en la pantalla. En este caso, queremos que empiece a dibujar a partir del pixel 5 en "x" y del pixel 2 en "y".

```python3
    inicio_X = 5
    inicio_Y = 2
```

Ahora empezamos a mostrar texto, para ello usamos la función **draw.text()** pasándole la ubicación en pixeles (x, y) donde empezara a escrbir el texto. Con **font** definimos una tipografía por defecto y con **fill** la intensidad de los pixeles.

```python3
    draw.text((inicio_X, inicio_Y+3), 'Integrantes:', font=font, fill=255)
    draw.text((inicio_X, inicio_Y+13), 'Javier Rosas', font=font, fill=255)
    draw.text((inicio_X, inicio_Y+23), 'A01738607', font=font, fill=255)
    draw.text((inicio_X, inicio_Y+33), 'Elian Cantalapiedra', font=font, fill=255)
    draw.text((inicio_X, inicio_Y+43), 'A01738462', font=font, fill=255)
```

Los mensajes de texto definidos con anterioridad aún no se muestran en la pantalla oled, para ello empleamos las siguientes funciones: **disp.image()** carga el objeto imagen que habíamos creado, con **disp.show()** mostramos ahora si la imagen en pantalla y mantenemos este mensaje por 5 segundos con **time.sleep()**.

```python3
    disp.image(image)
    disp.show()
    time.sleep(5)
```

Nuevamente con **disp.fill(0)** borramos la pantalla y aplicamos los cambios con **disp.show()**.

```python3
    disp.fill(0)
    disp.show()
```

Ahora se enviará un mensaje por terminal, para ello creamos nuevamente una imagen, un objeto draw, cargamos una fuente predeterminada y una variable para almacenar el texto.

```python3
    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    mensaje = ""
```

Ahora solicitamos un mensaje por terminal al usuario y lo almacenamos en la variable **"mensaje"**. Dicho mensaje debe ser menor a 50 caracteres de longitud para que pueda mostrarse sin cortes en la pantalla oled, esta verificación la hacemos en un **bucle while** el cual no se romperá hasta que el mensaje a mostrar tenga una longitud menor a 50.

```python3
    while True:
        mensaje = str(input("Escribe un mensaje para mostrar en la Raspberry: "))
        if len(mensaje) <= 50:
            break
```

Por último, mostramos el mensaje en pantalla definiendo el texto con **draw.text()**, cargando la imagen en la pantalla oled con **disp.image()** y mostrandolo con **disp.show()**.

```python3
    draw.text((inicio_X, inicio_Y+1), mensaje, font=font, fill=255)
    disp.image(image)
    disp.show()
```

Finalmente, se manda a llamar a la función para mostrar los datos en pantalla.

```python3
mensajes()
```