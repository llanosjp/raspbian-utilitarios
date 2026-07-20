# OpenCode en Raspberry Pi 5

Instrucciones para instalar OpenCode en Raspberry Pi 5 con Debian/Raspberry Pi OS.

## Requisitos

- Raspberry Pi 5 con 8GB RAM
- Debian o Raspberry Pi OS (aarch64)
- SSH habilitado

## Instalación automática

```bash
curl -fsSL https://get.opencode.ai | sh
```

## Instalación manual

```bash
# 1. Descargar
curl -LO https://github.com/opencode-ai/releases/latest/download/opencode-linux-arm64

# 2. Hacer ejecutable
chmod +x opencode-linux-arm64

# 3. Mover a PATH
sudo mv opencode-linux-arm64 /usr/local/bin/opencode

# 4. Verificar
opencode --version
```

## Configurar API Key

```bash
export OPENAI_API_KEY=YOUR_API_KEY
```

Para obtener una API key, registrate en [opencode.ai](https://opencode.ai).

## Uso

```bash
opencode
```

## Habilitar SSH en Raspberry Pi nueva

1. Crear archivo vacío `ssh` en la partición boot de la SD card
2. Insertar y encender el Pi
3. Conectarse:

```bash
ssh pi@<IP-DEL-PI>
```

Contraseña por defecto: `raspberry`

4. Actualizar:

```bash
passwd
sudo apt update && sudo apt upgrade -y
```
