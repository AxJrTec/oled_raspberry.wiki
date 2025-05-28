# Esperados
***Comunicación exitosa con la pantalla oled:***
- Se establece una correcta comunicación I2C entre la pantalla oled de 128x64 y las Raspberry Pi 4 utilizando la librería adafruit-circuitpython-ssd1306.
- La pantalla oled enciende y responde a los comandos de actualización de imagen.

***Visualización de los nombres del equipo:***
- Se imprime de forma correcta el nombre de cada integrante del equipo sin cortes y sin superposición con otros mensajes.
- Tras el paso de 5 segundos se limpia la pantalla por completo.

***Entrada de mensajes por el usuario:***
- Se pide por terminal al usuario un string con una longitud máxima de 50 caracteres.
- El mensaje introducido por el usuario es mostrado en la pantalla oled. 

# Obtenidos
Todos los resultados esperados fueron logrados sin complicaciones, se estableció una correcta comunicación I2C entre la Raspberry Pi 4 y la pantalla oled, dicha comunicación permitió mostrar el despliegue de los nombres del equipo para posteriormente solicitar una entrada al usuario por terminal, mostrando después esa entrada de terminal en la pantalla oled. Todo esto se hizo sin cortes en los mensajes o superposición de los mismos.

## Video de demostración
https://drive.google.com/file/d/1kYW5QWXN7QSuPTK0mXVbcx8JLi_CEuyc/view?usp=drivesdk