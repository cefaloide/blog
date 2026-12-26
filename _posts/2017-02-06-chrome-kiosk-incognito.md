---
title: "Archivo ejecutable .bat para abrir chrome en modo kiosk e incognito"
date: 2017-02-06 15:05:39
categories: ["Web"]
tags: [".bat", "chrome", "incognito", "kiosk"]
---
Para hacer un archivo ejecutable que abra el navegador Chrome en modo kiosk se debe crear un archivo de texto y guardar en formato .bat con el siguiente contenido:

```bat
start chrome.exe --kiosk http://joanruedapauweb.com
```

Si se quiere abrir una web que se encuentra en el propio ordenador, se puede navegar por las carpetas de la siguiente manera:

```bat
::	Ejemplo estructura
::	archivo.bat
::		|->	nombre_carpeta
::				|-> index.html

start chrome.exe --incognito --kiosk %cd%\nombre_carpeta\index.html
```

En el ejemplo anterior también se abre en modo incógnito.
