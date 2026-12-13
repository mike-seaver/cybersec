# Funciones para Bash y Zsh

Funciones para **Bash** y **Zsh** para agilizar tu flujo de trabajo.

## Índice

- [Instrucciones](#instrucciones)
- [Entorno](#entorno)
  - [kittyroot](#kittyroot) · Reabre kitty como root
- [Preparación del entorno](#preparación)
  - [settarget](#settarget) · Fija la máquina objetivo
  - [mkt](#mkt) · Crea la estructura de carpetas
  - [mkt (alternativa)](#mkt-alternativa) · Crea la estructura de carpetas
- [Reconocimiento](#reconocimiento)
  - [extractPorts](#extractports) · Lista los puertos abiertos de un escaneo grepable (`-oG`)
  - [extractPorts (alternativa)](#extractports-alternativa) · Lista los puertos de un escaneo normal (`-oN`)
- [Limpieza](#limpieza)
  - [rmk](#rmk) · Borra un archivo de forma segura

## Instrucciones

1. Pega las funciones al final de `~/.zshrc` (o `~/.bashrc` si usas Bash).
2. Recarga la configuración: `source ~/.zshrc` (o `source ~/.bashrc` si usas Bash)
3. Instala las dependencias (Debian/Ubuntu): `sudo apt install xclip scrub`

> ⚠️ Revisa el código antes de añadirlo: lee los comentarios de cada función, entiende qué hace y adapta las rutas a las de tu sistema.

> ⚠️ Cuando añadas una función asegúrate de que no exista otra con el mismo nombre. Si ese es el caso necesitarás renombrar la función, comentarla o eliminála.

[↑ Volver al índice](#índice)

## Entorno

### kittyroot

```bash
function kittyroot(){
    # Abre una kitty nueva en segundo plano, sin mensajes,
    # y la desvincula de esta terminal para que no se cierre con ella
    /opt/kitty/bin/kitty &>/dev/null &
    disown

    # Espera a que la nueva ventana arranque
    sleep .25

    # Busca el PID del primer proceso kitty y lo cierra
    local pid
    pid=$(ps aux | grep "kitty" | head -n 1 | awk '{print $2}')
    kill -15 "$pid"
}
```
[↑ Volver al índice](#índice)

## Preparación

### settarget

```bash
# settarget: guarda la IP y el nombre de la máquina objetivo 
# Ruta destino almacena: ~/.config/bin/target.

# Por sí sola no muestra nada
# Otras herramientas pueden leer este archivo
# El uso más habitual es un módulo de la polybar

# Uso: settarget 10.10.10.5 maquinaObjetivo
function settarget(){
    local ip_address="$1"
    local machine_name="$2"
    mkdir -p "$HOME/.config/bin"
    echo "$ip_address $machine_name" > "$HOME/.config/bin/target"
}

# cleartarget: borra el objetivo (la barra mostrará "No target").
# Uso: cleartarget
function cleartarget(){
    echo '' > "$HOME/.config/bin/target"
}
```

**Script de ejemplo** que podría usar la **polybar**.

```bash
#!/bin/bash
# ~/.config/bin/target_to_hack.sh
# Muestra el objetivo fijado con settarget, o "No target" si no hay ninguno.
# Dale permisos de ejecución: chmod +x ~/.config/bin/target_to_hack.sh

read -r ip_address machine_name < "$HOME/.config/bin/target" 2>/dev/null
if [ -n "$ip_address" ] && [ -n "$machine_name" ]; then
    echo "🎯 $ip_address - $machine_name"
else
    echo "🎯 No target"
fi
```

**Módulo de ejemplo** en la configuración de la polybar (añade `target` a la lista `modules-*` de tu barra):

```ini
; Ejecuta el script cada 2 segundos y muestra su salida en la barra
[module/target]
type = custom/script
interval = 2
exec = ~/.config/bin/target_to_hack.sh
```

[↑ Volver al índice](#índice)

### mkt

```bash
# mkt: crea la estructura de carpetas de trabajo en el directorio actual.
# -p: no da error si las carpetas ya existen.
# Uso: mkt

function mkt(){
    mkdir -p {nmap,content,exploits,scripts}
}

# El resultado sería este:
# .
# ├── content
# ├── exploits
# ├── nmap
# └── scripts
```
[↑ Volver al índice](#índice)

#### mkt (alternativa)

```bash
# mkt (versión ampliada): misma idea, con subcarpetas. Elige esta o la anterior.
# No uses las dos: tienen el mismo nombre.
# Las llaves {a,b} se expanden: content/{web,files} = content/web content/files
# Uso: mkt

function mkt(){
    mkdir -p -- \
        nmap \
        content/{ldap,web,files,hashes} \
        exploits \
        scripts/{tools,payloads}
}

# El resultado sería este:
# .
# ├── content
# │    ├── files
# │    ├── hashes
# │    ├── ldap
# │    └── web
# ├── exploits
# ├── nmap
# └── scripts
#     ├── payloads
#     └── tools
```
[↑ Volver al índice](#índice)

## Reconocimiento

### extractPorts

```bash
# extractPorts: muestra la IP y los puertos abiertos de un escaneo de nmap
# El listado de puertos será copiado al portapapeles listos para el siguiente escaneo.
#
# Formato: SOLO funciona sobre la salida GREPABLE de nmap (-oG).
#
# Uso:
#   nmap -p- --open -sS --min-rate 5000 -n -Pn 10.10.10.5 -oG allPorts
#   extractPorts allPorts
#   nmap -sCV -p<pega aquí con Ctrl+Shift+V> 10.10.10.5 -oN targeted
#
# Requiere xclip para almacenar en el portapapeles
# En Debian: sudo apt install xclip
# Sin él, muestra los puertos pero NO los copia
#
# xclip solo funciona en sesiones X11 (lo habitual en Kali). 
# En Wayland, cambia
# xclip -sel clip
# por
# wl-copy
# En Debian: sudo apt install wl-clipboard
# Para saber cuál usas: echo $XDG_SESSION_TYPE (responde x11 o wayland)

function extractPorts(){
    ports="$(cat "$1" | grep -oP '\d{1,5}/open' | awk '{print $1}' FS='/' | xargs | tr ' ' ',')"
    ip_address="$(cat "$1" | grep -oP '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}' | sort -u | head -n 1)"
    echo -e "\n[*] Extracting information...\n" > extractPorts.tmp
    echo -e "\t[*] IP Address: $ip_address" >> extractPorts.tmp
    echo -e "\t[*] Open ports: $ports\n" >> extractPorts.tmp
    echo $ports | tr -d '\n' | xclip -sel clip
    echo -e "[*] Ports copied to clipboard\n" >> extractPorts.tmp
    cat extractPorts.tmp; rm extractPorts.tmp
}

}
```
[↑ Volver al índice](#índice)

### extractPorts (alternativa)

```bash
# extractPortsN: muestra los puertos abiertos separados por comas (22,80,443).
# No copia al portapapeles ni necesita xclip.
#
# Formato: SOLO la salida NORMAL de nmap (-oN), la de las líneas tipo
# "22/tcp open ssh". Para la salida grepable (-oG) usa extractPorts.
#
# Uso:
#   nmap -p- --open -sS --min-rate 5000 -n -Pn 10.10.10.5 -oN allPorts
#   extractPortsN allPorts
#
# grep '^[0-9]'   -> solo las líneas que empiezan por número (las de los puertos)
# cut -d/ -f1     -> se queda con lo que hay antes de la "/" (el número de puerto)
# paste -sd,      -> une todas las líneas en una (-s) separándolas con comas (-d,)

function extractPortsN(){
    grep --color=never '^[0-9]' "$1" | cut -d/ -f1 | paste -sd,
}
```
[↑ Volver al índice](#índice)

## Limpieza

### rmk

```bash
# rmk: sobrescribe un archivo varias veces y lo borra, para dificultar su recuperación.
# Uso: rmk archivo
#
# Requiere scrub (sudo apt install scrub).
# Sin él, la primera línea da "command not found" y solo se aplica shred
# El archivo se borra igualmente pero con una pasada de sobrescritura menos.
#
# Aviso: en discos SSD y en sistemas de archivos con journal o copy-on-write
# (ext4, btrfs), sobrescribir no garantiza que los datos desaparezcan del todo.

function rmk(){
    scrub -p dod "$1"        # sobrescritura con el patrón DoD
    shred -zun 10 -v "$1"    # 10 pasadas, una final con ceros (-z), y borra el archivo (-u)
}
```
[↑ Volver al índice](#índice)
