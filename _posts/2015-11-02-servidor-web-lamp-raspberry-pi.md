---
title: "Servidor Web LAMP Raspberry Pi"
date: 2015-11-02 21:38:20
categories: ["Raspberry Pi"]
tags: ["LAMP", "Raspberry Pi", "Server", "Servidor"]
---
Hoy explicaré como hacerte un servidor **LAMP** (Linux Apache MySQL PHP) con tu Raspberry Pi.

<!--more-->

En primer lugar debes asegurarte de tener [**configurada la IP fija,** aquí se explica como.]({{ site.baseurl }}{% post_url 2015-10-31-ip-estatica-fija-raspberry-pi %})

En segundo lugar debes **actualizar el apt-get** para preparar las instalaciones, así que en línea de comando escribes las sentencias correspondientes:

```bash
sudo apt-get update
sudo apt-get upgrade
```

Y ya pasamos por fin a las intalaciones 🙂

Instalamos **Apache**:

```bash
sudo apt-get install apache2
```

Instalamos **PHP** y varios paquetes:

```bash
sudo apt-get install php5
sudo apt-get install libapache2-mod-php5 libapache2-mod-perl2 php5 php5-cli php5-common php5-curl php5-dev php5-gd php5-imap php5-ldap php5-mhash php5-mysql php5-odbc
```

Podemos crear un archivo **phpinfo** para ver la información:

```bash
sudo nano /var/www/html/info.php
```

Dentro del archivo escribimos:

```php
<?php
      phpinfo();
?>
```

Ahora podemos comprobar entrando en el navegador web desde la Raspberry la url: http://localhost/info.php

O si nos conectamos de manera remota (en el ejemplo la ip es 192.168.1.100), introducimos la siguiente url en nuestro navegador web: http://192.168.1.100/info.php

Podremos ver algo parecido a esto:  
[![capturaphpinfo]({{ '/assets/uploads/2015/11/capturaphpinfo.png' | relative_url }}){: width="300"}]({{ '/assets/uploads/2015/11/capturaphpinfo.png' | relative_url }})

Instalamos **MySQL**:

```bash
sudo apt-get install mysql-server
```

Ahora podemos instalar **phpMyAdmin** para gestionar via web la Base de Datos, para ello primero haremos:

```bash
sudo apt-get install libapache2-mod-auth-mysql php5-mysql phpmyadmin
```

Mientras se instala nos pedirá el tipo de servidor instalado, seleccionamos «apache2».  
También nos preguntará la contraseña que tiene la base de datos y nos pedirá una contraseña para el phpMyAdmin.

Ahora queda **configurar Apache** para trabajar con **phpMyAdmin**:

```bash
sudo nano /etc/apache2/apache2.conf
```

Y añadimos al final del documento (recuerda que puedes avanzar más rápido con Ctrl+V) la siguiente línea:

```text
Include /etc/phpmyadmin/apache.conf
```

Guardamos el documento y reiniciamos apache:

```bash
sudo /etc/init.d/apache2 restart
```

Ahora si introducimos en el navegador web de la Rapberry:  
http://localhost/phpmyadmin

O si lo hacemos desde remoto (en el ejemplo la ip es 192.168.1.100), introducimos en nuestro navegador web: http://192.168.1.100/phpmyadmin

Nos aparecerá la pantalla de login de phpmyadmin:

[![capturaphpmyadmin]({{ '/assets/uploads/2015/11/capturaphpmyadmin.png' | relative_url }}){: width="252"}]({{ '/assets/uploads/2015/11/capturaphpmyadmin.png' | relative_url }})

Ahora ya podemos gestionar por la web la base de datos, bieeen!

**Fuentes:**<https://geekytheory.com/tutorial-raspberry-pi-crear-servidor-web/>

<http://www.geothread.net/building-a-lamp-server-on-the-raspberry-pi-computer/>

<http://raspipress.com/2012/09/tutorial-install-phpmyadmin-on-your-raspberry-pi/>
