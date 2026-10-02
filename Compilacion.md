# Compilación y flasheo

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-10-02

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

`board_build.partitions = partitions/default_8MB.csv` (8 MB, por defecto). Para
4 MB usar `default.csv`; para 16 MB usar `default_16MB.csv`.

## 4. Uso de memoria (v3.9.0)

- RAM: ~23 % · Flash: ~35 % (con partición de 8 MB).

## 5. Nota del entorno

Si el comando `pio` del PATH intenta descargar `tool-scons` (conflicto de cores
de PlatformIO), usar el core que coincide con el paquete cacheado, p. ej.
`~/.platformio/penv/Scripts/pio.exe` (core 6.2.0).

## 6. Verificación

- `pio run` termina en `SUCCESS` y crea `firmware.bin`.
- SHA-256 del binario publicado en `firmware_manifest.json`.
