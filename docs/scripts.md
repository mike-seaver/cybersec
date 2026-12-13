# Scripts

Conjunto de scripts que pueden ayudarte con tu trabajo.

> ⚠️ Si estás comenzando puedes tratar de hacer los tuyos propios como ejercicio.

## Índice

- [Acerca de los scripts](#acerca-de-los-scripts)
- [whichSystem.py](#whichsystempy) · Identifica el Sistema Operativo
- [portScan.sh](#portscansh) · Escaner de puertos usando Bash

## Acerca de los scripts

#### 1. Identificar el lenguaje

Cada script indica su lenguaje de dos formas:

- **La extensión** (`.py` para Python, `.sh` para Bash).
- **La primera línea del código**, llamada *shebang*, indica al sistema qué intérprete debe ejecutarlo.

| Lenguaje | Extensión | Shebang (primera línea) |
|---|---|---|
| Python | `.py` | `#!/usr/bin/env python3` |
| Bash | `.sh` | `#!/bin/bash` |

> ⚠️ El shebang tiene que ser **la primera línea** del archivo, sin líneas en blanco ni espacios antes.

#### 2. Darle permisos de ejecución

```bash
chmod +x whichSystem.py
```

#### 3. Ubicarlo en un directorio del PATH

La variable `PATH` es la lista de directorios donde la shell busca los comandos. Si el script está en uno de ellos, podrás ejecutarlo desde cualquier carpeta escribiendo solo su nombre:

```bash
whichSystem.py 10.10.10.188
```

en lugar de la ruta completa (`/home/usuario/scripts/whichSystem.py 10.10.10.188`).

**Comprueba qué directorios tienes en el PATH:**

```bash
echo $PATH | tr ':' '\n'
```

**Opción recomendada: `~/.local/bin`** (solo para tu usuario, sin `sudo`):

```bash
mkdir -p ~/.local/bin
mv whichSystem.py ~/.local/bin/
```

En Kali y Debian, `~/.local/bin` se añade al PATH automáticamente al iniciar sesión, **si la carpeta ya existe**. Si la acabas de crear, cierra sesión y vuelve a entrar, o añade esta línea al final de `~/.zshrc` (o `~/.bashrc`) y ejecuta `source ~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

**Alternativa: `/usr/local/bin`** (para todos los usuarios del sistema, incluido root):

```bash
sudo mv whichSystem.py /usr/local/bin/
```

> 📝 **Elimnar la extensión (opcional):** Gracias al shebang, el script funciona igual sin `.py`. Si lo renombras al instalarlo, bastará con escribir `whichSystem`:
>
> ```bash
> mv whichSystem.py ~/.local/bin/whichSystem
> whichSystem 10.10.10.188
> ```
>
> A cambio, el nombre ya no indica el lenguaje: para saberlo, mira su primera línea (`head -n 1 ~/.local/bin/whichSystem`).

#### 4. Comprobar que funciona

```bash
which whichSystem.py      # debe mostrar la ruta donde lo has dejado
whichSystem.py 127.0.0.1
```

> 💡 Si la tecla Tab no autocompleta el nombre del script nuevo abre otra terminal.

[↑ Volver al índice](#índice)

## whichSystem.py

```python
#!/usr/bin/env python3
"""
whichSystem: estima el sistema operativo a partir del TTL de un ping.

Uso: whichSystem.py <ip>
Ejemplo: whichSystem.py 10.10.10.188

Es una ESTIMACIÓN, no una detección fiable:
  - Cada sistema empieza con un TTL por defecto:
      Linux/Unix       64
      Windows          128
      Equipos de red   255
  - Cada salto (router) le resta 1.
  - El TTL se puede cambiar a mano.
  - Algunos equipos no responden al ping
    (por ejemplo, el firewall de Windows lo bloquea por defecto).

TTL por defecto de otros sistemas: 
https://subinsb.com/default-device-ttl-values/

Para una detección más completa: 
nmap -O <ip> (requiere root).
"""

import re
import subprocess
import sys


def get_ttl(ip_address):
    # TTL de la respuesta a un ping, o None si no responde.
    # Lista de argumentos y sin shell: lo que se escriba como IP no se ejecuta como comando.
    # -c 1: un solo ping. -W 3: espera como máximo 3 segundos la respuesta.
    result = subprocess.run(["ping", "-c", "1", "-W", "3", ip_address],
                            capture_output=True, text=True)
    match = re.search(r"ttl=(\d+)", result.stdout, re.IGNORECASE)
    return int(match.group(1)) if match else None


def get_os(ttl):
    # Sistema más probable según el TTL recibido.
    if ttl <= 64:
        return "Linux/Unix"          # TTL inicial 64 (también macOS, Android...)
    if ttl <= 128:
        return "Windows"             # TTL inicial 128
    return "Dispositivo de red"      # TTL inicial 255 (routers, Cisco, Solaris...)


if __name__ == "__main__":
    if len(sys.argv) != 2:
        print(f"\n[!] Uso: {sys.argv[0]} <direccion-ip>\n")
        sys.exit(1)

    ip_address = sys.argv[1]
    ttl = get_ttl(ip_address)
    if ttl is None:
        print(f"\n[!] {ip_address} no responde al ping: no se puede estimar el sistema.\n")
        sys.exit(1)

    print(f"\n{ip_address} (ttl -> {ttl}): {get_os(ttl)}\n")

```

[↑ Volver al índice](#índice)

## portScan.sh

```bash
#!/bin/bash
# scan.sh: escáner de puertos TCP con /dev/tcp de bash.
# Basado en https://catonmat.net/tcp-port-scanner-in-bash
# Incluye la mejora comentada al final sobre el uso de tmieout
#
# Cambios respecto al original:
#   - Muestra solo los puertos abiertos y oculta los errores de conexión.
#   - Comprueba los puertos en paralelo, por lotes de $lote.
#   - Pasa host y puerto como argumentos a bash -c (no se pueden inyectar comandos).
#
# Requiere bash: /dev/tcp es una función de bash, no funciona en sh, dash ni zsh.
#
# Uso: ./scan.sh <host> <puerto | puertos | rango>
#   ./scan.sh 10.10.10.5 80
#   ./scan.sh 10.10.10.5 22,80,443
#   ./scan.sh 10.10.10.5 1-65535
#
# A tener en cuenta:
# - Los resultados salen desordenados, porque se comprueban en paralelo.
#     Para ordenarlos: ./scan.sh 10.10.10.5 1-65535 | sort -n -k2.
# - El tiempo depende del equipo.
# - Si hay nmap disponible, es mejor opción.
# - Este script tiene sentido en una máquina comprometida donde no hay herramientas de escaneo,
#   allí lo habitual es escanear rangos concretos o los puertos más comunes, no los 65.535.

lote=500   # puertos que se comprueban a la vez

scan() {
  if [[ -z $1 || -z $2 ]]; then
    echo "Usage: $0 <host> <port, ports, or port-range>"
    return
  fi

  local host=$1
  local ports=()
  case $2 in
    *-*)
      IFS=- read start end <<< "$2"
      for ((port=start; port <= end; port++)); do
        ports+=($port)
      done
      ;;
    *,*)
      IFS=, read -ra ports <<< "$2"
      ;;
    *)
      ports+=($2)
      ;;
  esac

  local n=0
  for port in "${ports[@]}"; do
    # Cada comprobación va en segundo plano (&) para hacer varias a la vez.
    timeout 1 bash -c 'echo >/dev/tcp/"$0"/"$1"' "$host" "$port" 2>/dev/null &&
      echo "port $port is open" &
    # Cada $lote puertos, espera a que terminen antes de lanzar más.
    (( ++n % lote == 0 )) && wait
  done
  wait
}

# Ctrl+C: detiene también las comprobaciones que estén en marcha.
trap 'echo -e "\n[!] Saliendo..."; kill $(jobs -p) 2>/dev/null; exit 1' INT

scan "$@"
```

[↑ Volver al índice](#índice)
