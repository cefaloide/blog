---
title: "Pantalla OLED 4Pin Arduino"
date: 2015-10-04 10:14:06
categories: ["Arduino"]
tags: ["arduino", "display", "oled", "pantalla"]
---
Hola, voy a explicar como conectar una pantalla OLED de 4Pins como esta:

[![oled]({{ '/assets/uploads/2015/10/oled.jpg' | relative_url }}){: width="300"}]({{ '/assets/uploads/2015/10/oled.jpg' | relative_url }})

<!--more-->

Si empezamos por el Software, en primer lugar se deben descargar las librerías (library) de Arduino requeridas que proporciona Adafruit:  
<https://github.com/adafruit/Adafruit_SSD1306>  
<https://github.com/adafruit/Adafruit-GFX-Library>

Si no has instalado ninguna librería de Arduino anteriormente consulta [este post donde se explican varias maneras de hacerlo]({{ site.baseurl }}{% post_url 2015-09-30-importar-librerias-library-arduino %}).

Después de instalar las bibliotecas, puedes cargar un ejemplo entrando en Archivo-> Ejemplos-> Adafruit SSD1306-> ssd1306\_128x64\_i2c

[![ejemplo]({{ '/assets/uploads/2015/10/ejemplo.png' | relative_url }}){: width="300"}]({{ '/assets/uploads/2015/10/ejemplo.png' | relative_url }})

Una vez cargamos el ejemplo yo en mi caso he tenido que modificar la siguiente línea:

```cpp
 display.begin(SSD1306_SWITCHCAPVCC, 0x3D);  // initialize with the I2C addr 0x3D (for the 128x64)
```

Cambiando 0x3D por 0x3C

```cpp
 display.begin(SSD1306_SWITCHCAPVCC, 0x3C);  // initialize with the I2C addr 0x3D (for the 128x64)
```

Ahora vayamos a la conexión del hardware que se debe hacer de la siguiente manera:

[![esquema OLED arduino]({{ '/assets/uploads/2015/10/esquema.png' | relative_url }}){: width="242"}]({{ '/assets/uploads/2015/10/esquema.png' | relative_url }})

¡Ojo! Yo en mi Oled tengo el VCC y el GND cambiados de sitio, no os fijéis en la posición y fijaros en la palabra que aparece en vuestra OLED.

**OLED -> ARDUINO**  
VCC -> 5V  
GND -> GND  
SCL -> SCL  
SDA -> SDA

¡Ya hemos terminado!

Finalmente si subimos el ejemplo al Arduino podremos ver el resultado.

**Fuentes:**

{% include youtube.html id="VEZGn0zYHiE" title="1-Day Project: Arduino Uno and I2C OLED Display Challenge" %}

{% include youtube.html id="A9EwJ7M7OsI" title="Arduino Tutorial: 0.96' 128x64 I2C OLED Display tutorial with review and drivers" %}
