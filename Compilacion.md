# Compilación y flasheo

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-09-28

## 1. Requisitos

- [PlatformIO Core](https://platformio.org/) (probado con espressif32 / Arduino core 3.x).
- Librerías (en `platformio.ini`): ArduinoJson 6, OneWire, DallasTemperature,
  Adafruit SHT31 / AHTX0 / ADS1X15, PubSubClient, WebSockets.

## 2. Compilar y grabar

```bash
pio run              # compila → .pio/build/<env>/firmware.bin
pio run -t upload    # graba por puerto serie
pio device monitor   # monitor serie (115200)
```

## 3. Tabla de particiones

`board_build.partitions = partitions/default.csv` (4 MB). Para 8/16 MB cambiar a
`partitions/default_8MB.csv` o `partitions/default_16MB.csv`.

## 4. Uso de memoria (v3.1.0)

- RAM: ~18 % · Flash: ~73 % (con partición de 4 MB).

## 5. Nota del entorno

Si el comando `pio` del PATH intenta descargar `tool-scons` (conflicto de cores
de PlatformIO), usar el core que coincide con el paquete cacheado, p. ej.
`~/.platformio/penv/Scripts/pio.exe` (core 6.2.0).

## 6. Verificación

- `pio run` termina en `SUCCESS` y crea `firmware.bin`.
- SHA-256 del binario publicado en `firmware_manifest.json`.
