---
title: "Cómo convertí mis newsletters en un pódcast personal cada lunes"
date: 2026-11-16 14:01:22
categories: ["AI"]
tags: ["ai"]
---
Me encantan las newsletters. El problema es que me encantan demasiado: me suscribo a todas las que parecen interesantes y, al final de la semana, tengo una pila de correos sin leer que me genera más culpa que conocimiento. Así que decidí automatizar el problema: un pequeño sistema que cada lunes recoge las newsletters de la semana, las resume y me las envía convertidas en un audio de pocos minutos que escucho mientras desayuno o voy al trabajo.

En este post te cuento cómo funciona y cómo puedes montarlo tú también.

<!--more-->

## La idea

El flujo es muy simple y tiene cuatro pasos:

1. **Recoger:** un script lee los correos de la semana que tengo etiquetados como «Newsletters» en Gmail.
2. **Resumir:** le pasa todo ese contenido a Claude, el modelo de IA de Anthropic, con una instrucción clara: escribe un guion para ser escuchado, agrupado por temas y no por newsletter.
3. **Convertir en voz:** el guion se transforma en un MP3 con una voz neuronal en español que suena sorprendentemente natural.
4. **Enviar:** me llega un correo con el audio adjunto y, en el cuerpo, unos pocos enlaces que merece la pena leer con calma.

Todo esto se ejecuta solo, cada lunes a primera hora, sin que mi ordenador tenga que estar encendido.

## Las piezas

**Gmail y un filtro.** Lo primero es separar las newsletters del resto del correo. En Gmail creé una etiqueta llamada «Newsletters» y filtros que la aplican automáticamente.

**Un script en Python.** El script se conecta a Gmail por IMAP (en modo solo lectura, así que no borra ni marca nada), extrae el texto de cada newsletter y limpia el HTML. Para conectarse usa una *contraseña de aplicación* de Google, que es una contraseña específica para este uso y que se puede revocar en cualquier momento sin tocar la principal.

**Claude para resumir.** La parte más interesante es el prompt. No le pido «un resumen» sin más, sino un guion pensado para el oído: texto corrido sin listas ni URLs, un saludo con un adelanto de los temas, transiciones naturales y una despedida. También le pido que combine las noticias que se repiten entre varias fuentes y que diga de qué newsletter sale cada cosa. El resultado se parece más a un pódcast que a un resumen automático.

**Una voz en español.** Para convertir el texto en audio uso edge-tts, una librería que aprovecha las voces neuronales de Microsoft. Es gratuita, no necesita clave y tiene voces de España, México, Argentina y otros países. Como no es un servicio oficial, si algún día deja de funcionar se puede cambiar fácilmente por alternativas de pago como OpenAI o ElevenLabs.

**GitHub Actions como reloj.** Para que todo se ejecute solo, el script vive en un repositorio privado de GitHub con un workflow programado. GitHub lo lanza cada lunes en sus servidores, gratis, y las credenciales se guardan como *secrets* cifrados que nadie puede leer, ni siquiera yo una vez guardados.

## Lo que aprendí por el camino

- **Repositorio privado, mejor.** En los repositorios públicos, GitHub desactiva los workflows programados tras 60 días sin actividad. En un proyecto que no tocas nunca, eso significa que dejaría de funcionar a los dos meses sin avisar.
- **Las contraseñas de aplicación van sin espacios.** Google las muestra en bloques de cuatro para que sean legibles, pero hay que pegarlas seguidas.
- **La API de Claude es independiente de la suscripción.** Aunque pagues Claude Pro, la API se paga aparte con créditos prepagados. La buena noticia es que cada resumen semanal cuesta unos céntimos.
- **Escribir para el oído es distinto.** Los primeros resúmenes eran correctos pero aburridos de escuchar. Pedir explícitamente un guion hablado, con números escritos para ser leídos y sin URLs, marcó la diferencia.

## El resultado

Ahora los lunes empiezan con un pequeño pódcast hecho a medida: lo más importante de la semana, organizado por temas, con la voz que he elegido y a la velocidad que prefiero. Las newsletters siguen llegando, pero ya no se acumulan. Y si algo me interesa de verdad, tengo el enlace en el correo para profundizar.

Si quieres montarlo tú, solo necesitas una cuenta de Gmail, una de GitHub y una clave de la API de Claude. El montaje lleva una tarde, y a partir de ahí funciona solo.
