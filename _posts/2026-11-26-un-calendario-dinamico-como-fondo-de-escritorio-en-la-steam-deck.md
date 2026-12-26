---
title: "Un calendario dinámico como fondo de escritorio en la Steam Deck"
date: 2026-11-26 11:40:49
categories: ["Off Topic"]
tags: []
---
[![Fondo de escritorio con el calendario de 2026 y el día de hoy marcado]({{ '/assets/uploads/2026/11/fondo_calendar.png' | relative_url }}){: width="1024"}]({{ '/assets/uploads/2026/11/fondo_calendar.png' | relative_url }})

Con un script de Python de unas 150 líneas, el Modo Escritorio de la Steam Deck muestra como fondo el calendario de todo el año, con el día de hoy marcado y actualizado solo cada día.

El resultado: los 12 meses en una cuadrícula de 3 columnas y 4 filas, la semana empezando en lunes, los días pasados atenuados, el mes actual recuadrado y hoy dentro de un círculo azul.

<!--more-->

**Qué necesitas:**

- Una Steam Deck en **Modo Escritorio** (KDE Plasma). En el Modo Juego no hay fondo de escritorio.
- La terminal **Konsole**, que viene instalada.
- Nada más: el script solo usa la biblioteca estándar de Python, así que no hay que instalar paquetes ni desbloquear el sistema de archivos de SteamOS.

**Cómo funciona:** el script dibuja el calendario como imagen SVG (que KDE acepta como fondo) y lo aplica con el comando `plasma-apply-wallpaperimage`. Todo queda dentro de tu carpeta personal, así que las actualizaciones de SteamOS no lo borran.

## Paso 1: crear la carpeta y guardar el script

El script vivirá en `~/scripts`, es decir, en `/home/deck/scripts`. El símbolo `~` equivale a tu carpeta personal; no confundir con `/scripts` en la raíz del sistema.

Abre Konsole y crea la carpeta:

```bash
mkdir -p ~/scripts
cd ~/scripts
```

Copia el código de la sección siguiente en un archivo llamado `calendario_fondo.py` dentro de esa carpeta. Puedes hacerlo con el editor Kate, o desde Dolphin: **Carpeta personal** → `scripts` → clic derecho → **Crear nuevo → Archivo de texto**.

Si lo has descargado, muévelo desde Descargas:

```text
cp ~/Downloads/calendario_fondo.py ~/scripts/calendario_fondo.py
```

Por último, dale permiso de ejecución:

```bash
chmod +x ~/scripts/calendario_fondo.py
```

## El script completo

Este es el contenido de `calendario_fondo.py`. Los colores están al principio por si quieres cambiarlos.

```python
#!/usr/bin/env python3
"""Genera un fondo de escritorio con el calendario anual y el día actual marcado.

Pensado para el Modo Escritorio (KDE Plasma) de la Steam Deck. Solo usa la
biblioteca estándar de Python (SteamOS no trae Pillow) y genera un SVG, que
Plasma acepta como fondo.

Uso:
    python3 calendario_fondo.py              # genera y aplica el fondo
    python3 calendario_fondo.py --no-aplicar # solo genera el archivo
"""
import argparse
import calendar
import datetime as dt
import glob
import os
import subprocess

MESES = ["Enero", "Febrero", "Marzo", "Abril", "Mayo", "Junio", "Julio",
         "Agosto", "Septiembre", "Octubre", "Noviembre", "Diciembre"]
DIAS = ["L", "M", "X", "J", "V", "S", "D"]

# Colores (cámbialos a tu gusto)
FONDO_1 = "#0f1724"
FONDO_2 = "#1b2838"
TEXTO = "#c7d5e0"
TENUE = "#5c6f80"
FINDE = "#7f93a6"
ACENTO = "#1a9fff"          # azul Steam
MES_ACTUAL = "#66c0f4"
PASADO = "#3d4c5a"
FUENTE = "Noto Sans, DejaVu Sans, sans-serif"


def generar_svg(hoy: dt.date, ancho: int, alto: int, cols: int = 3,
                margen: float = 0.07) -> str:
    cal = calendar.Calendar(firstweekday=0)  # semana empieza en lunes
    filas = -(-12 // cols)
    margen_x = ancho * margen          # margen izquierdo/derecho
    margen_y = alto * margen           # margen superior/inferior
    titulo_h = alto * (0.12 if filas <= 3 else 0.10)
    abajo = margen_y
    hueco_x = ancho * (0.025 if cols >= 4 else 0.06)
    hueco_y = alto * (0.025 if filas <= 3 else 0.012)
    bloque_w = (ancho - 2 * margen_x - (cols - 1) * hueco_x) / cols
    bloque_h = (alto - margen_y - titulo_h - abajo - (filas - 1) * hueco_y) / filas
    celda_h = bloque_h / 8.2          # nombre + cabecera + 6 semanas
    # Evita que los días queden demasiado separados en horizontal
    celda_w = min(bloque_w / 7, celda_h * 2.1)
    sobra = bloque_w - celda_w * 7
    bloque_w = celda_w * 7
    hueco_x += sobra * cols / max(cols - 1, 1)
    fs = celda_h * 0.62               # tamaño de letra de los días

    o = []
    o.append(f'<svg xmlns="http://www.w3.org/2000/svg" width="{ancho}" '
             f'height="{alto}" viewBox="0 0 {ancho} {alto}">')
    o.append(f'<defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1">'
             f'<stop offset="0" stop-color="{FONDO_1}"/>'
             f'<stop offset="1" stop-color="{FONDO_2}"/></linearGradient></defs>')
    o.append(f'<rect width="100%" height="100%" fill="url(#g)"/>')
    o.append(f'<g font-family="{FUENTE}">')

    # Título: año + fecha de hoy
    dia_sem = ["lunes", "martes", "miércoles", "jueves", "viernes",
               "sábado", "domingo"][hoy.weekday()]
    o.append(f'<text x="{margen_x}" y="{margen_y + titulo_h * 0.68}" fill="{TEXTO}" '
             f'font-size="{titulo_h * 0.55}" font-weight="700">{hoy.year}</text>')
    o.append(f'<text x="{ancho - margen_x}" y="{margen_y + titulo_h * 0.68}" fill="{ACENTO}" '
             f'font-size="{titulo_h * 0.28}" text-anchor="end">'
             f'{dia_sem} {hoy.day} de {MESES[hoy.month - 1].lower()}</text>')

    for m in range(1, 13):
        c, f = (m - 1) % cols, (m - 1) // cols
        x0 = margen_x + c * (bloque_w + hueco_x)
        y0 = margen_y + titulo_h + f * (bloque_h + hueco_y)
        es_actual = m == hoy.month

        if es_actual:
            o.append(f'<rect x="{x0 - celda_w * 0.15}" y="{y0 - celda_h * 0.1}" '
                     f'width="{bloque_w + celda_w * 0.3}" height="{bloque_h}" '
                     f'rx="{celda_h * 0.4}" fill="#ffffff" fill-opacity="0.05" '
                     f'stroke="{ACENTO}" stroke-opacity="0.5"/>')

        o.append(f'<text x="{x0 + celda_w * 0.1}" y="{y0 + celda_h * 0.85}" '
                 f'fill="{MES_ACTUAL if es_actual else TEXTO}" font-size="{fs * 1.15}" '
                 f'font-weight="700">{MESES[m - 1]}</text>')

        for i, d in enumerate(DIAS):
            cx = x0 + celda_w * (i + 0.5)
            o.append(f'<text x="{cx}" y="{y0 + celda_h * 1.95}" fill="{TENUE}" '
                     f'font-size="{fs * 0.8}" text-anchor="middle">{d}</text>')

        for s, semana in enumerate(cal.monthdatescalendar(hoy.year, m)):
            for i, fecha in enumerate(semana):
                if fecha.month != m:
                    continue
                cx = x0 + celda_w * (i + 0.5)
                cy = y0 + celda_h * (2.95 + s)
                color = FINDE if i >= 5 else TEXTO
                if fecha < hoy:
                    color = PASADO
                peso = "400"
                if fecha == hoy:
                    r = min(celda_w, celda_h) * 0.5
                    o.append(f'<circle cx="{cx}" cy="{cy - fs * 0.35}" r="{r}" '
                             f'fill="{ACENTO}"/>')
                    color, peso = "#ffffff", "700"
                o.append(f'<text x="{cx}" y="{cy}" fill="{color}" font-size="{fs}" '
                         f'font-weight="{peso}" text-anchor="middle">{fecha.day}</text>')

    o.append('</g></svg>')
    return "\n".join(o)


def main():
    p = argparse.ArgumentParser()
    p.add_argument("--ancho", type=int, default=1280)
    p.add_argument("--alto", type=int, default=800)
    p.add_argument("--columnas", type=int, default=3,
                   help="meses por fila (3 = 3x4, 4 = 4x3)")
    p.add_argument("--margen", type=float, default=0.07,
                   help="margen de los bordes, en fracción de la pantalla")
    p.add_argument("--carpeta", default=os.path.expanduser(
        "~/.local/share/wallpapers/calendario"))
    p.add_argument("--no-aplicar", action="store_true")
    a = p.parse_args()

    hoy = dt.date.today()
    os.makedirs(a.carpeta, exist_ok=True)
    # Nombre con fecha y hora: Plasma no recarga el fondo si la ruta no cambia
    for viejo in glob.glob(os.path.join(a.carpeta, "calendario-*.svg")):
        os.remove(viejo)
    marca = dt.datetime.now().strftime("%Y-%m-%d_%H%M%S")
    ruta = os.path.join(a.carpeta, f"calendario-{marca}.svg")
    with open(ruta, "w", encoding="utf-8") as fh:
        fh.write(generar_svg(hoy, a.ancho, a.alto, a.columnas, a.margen))
    print(f"Generado: {ruta}")

    if not a.no_aplicar:
        try:
            subprocess.run(["plasma-apply-wallpaperimage", ruta], check=True)
        except (FileNotFoundError, subprocess.CalledProcessError) as e:
            print(f"No se pudo aplicar el fondo (¿estás en Modo Escritorio?): {e}")


if __name__ == "__main__":
    main()
```

Tres decisiones de diseño que conviene explicar:

- **SVG en lugar de PNG:** generar un PNG requeriría Pillow, que SteamOS no trae. Un SVG es texto plano y KDE lo acepta como fondo.
- **Nombre con fecha y hora:** si el archivo del fondo se llama igual que el anterior, KDE no lo recarga. Por eso cada ejecución crea un archivo nuevo y borra el viejo.
- **Semana en lunes:** `calendar.Calendar(firstweekday=0)` hace que la semana empiece en lunes, como es habitual en España.

## Paso 2: ejecutarlo por primera vez

En Konsole:

```bash
python3 ~/scripts/calendario_fondo.py
```

El fondo debería cambiar al momento y la terminal mostrará algo así:

```text
Generado: /home/deck/.local/share/wallpapers/calendario/calendario-2026-11-26_120512.svg
Se ha definido con éxito el fondo de todos los escritorios con la imagen ...
```

La imagen se guarda en `~/.local/share/wallpapers/calendario/`. Si solo quieres generarla sin aplicarla, añade `--no-aplicar`.

## Paso 3: actualizarlo al entrar en Modo Escritorio

Para que el calendario se regenere cada vez que entras en Modo Escritorio, crea una entrada de inicio automático. Copia este bloque entero en Konsole:

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/calendario.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Calendario fondo
Exec=python3 /home/deck/scripts/calendario_fondo.py
EOF
```

Comprueba que se ha creado bien:

```bash
cat ~/.config/autostart/calendario.desktop
```

También puedes hacerlo de forma gráfica: en la configuración del sistema, sección **Sistema → Inicio automático**, pulsa **+ Añadir… → Añadir script de inicio de sesión…** y elige el script. Con cualquiera de los dos métodos, «Calendario fondo» aparecerá en esa lista.

## Paso 4 (opcional): actualizarlo a medianoche

Si dejas el Modo Escritorio abierto de un día para otro, el inicio automático no basta. Un temporizador de systemd lo regenera cada noche a las 00:00:

```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/calendario.service <<'EOF'
[Service]
Type=oneshot
ExecStart=/usr/bin/python3 %h/scripts/calendario_fondo.py
EOF
cat > ~/.config/systemd/user/calendario.timer <<'EOF'
[Timer]
OnCalendar=*-*-* 00:00:30
Persistent=true
[Install]
WantedBy=timers.target
EOF
systemctl --user enable --now calendario.timer
```

Para ver cuándo se ejecutará la próxima vez: `systemctl --user list-timers calendario.timer`.

## Personalización

El script acepta estas opciones; añádelas al comando o a la línea `Exec=` del inicio automático.

| Opción | Valor por defecto | Para qué sirve |
| --- | --- | --- |
| `--columnas` | 3 | Meses por fila: 3 da una cuadrícula de 3×4, 4 una de 4×3 |
| `--margen` | 0.07 | Margen de los bordes, en fracción de la pantalla (0.07 = 7 %) |
| `--ancho` / `--alto` | 1280 / 800 | Resolución; usa 1920 / 1080 con un monitor Full HD |
| `--carpeta` | `~/.local/share/wallpapers/calendario` | Dónde se guarda la imagen |
| `--no-aplicar` | — | Genera la imagen sin ponerla de fondo |

Ejemplo: `python3 ~/scripts/calendario_fondo.py --columnas 4 --margen 0.05`.

Los colores se cambian editando las constantes del principio del script (`FONDO_1`, `ACENTO`, etc.) con cualquier código hexadecimal.
