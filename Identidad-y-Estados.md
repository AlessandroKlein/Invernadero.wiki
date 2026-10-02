# Identidad y estados

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-10-02

## 1. Identidad del dispositivo

- **UID permanente**: `ESP32-XXXXXX` (derivado de los 24 bits bajos de la MAC).
- **device_id** (`GH001`) y **greenhouse_id** (`GREENHOUSE-001`).
- **Perfil de hardware**: `ESP32-GH-V1`; **firmware** `3.9.0`; **hardware** `rev0`.
- **config_schema** 1, **protocol** 1.

## 2. Capacidades

`WIFI, I2C, SPI, ONEWIRE, ADC, GPIO, RS485, MODBUS, PWM, OTA`.
Expuestas en `GET /api/v1/capabilities` para que el servidor construya la interfaz
dinámicamente.

## 3. Máquina de estados

```
BOOTING → INITIALIZING → SELF_TEST → NETWORK → RUN
                       (y SYNC / DEGRADED / ERROR / MAINTENANCE / UPDATING / RECOVERY)
```

- `UPDATING` durante la OTA; `RUN` al finalizar.

## 4. Causa de reinicio

`POWER_ON | SOFTWARE_RESET | WATCHDOG | BROWNOUT | PANIC | OTA | FACTORY_RESET | UNKNOWN`
(leída de `esp_reset_reason()`, expuesta en `/api/v1/device` y `/api/v1/diagnostics`).

## 5. Calidad de datos

Cada lectura lleva `value, unit, timestamp, quality`:

`GOOD | WARNING | INVALID | TIMEOUT | OUT_OF_RANGE | CALIBRATION | DISCONNECTED`

Un valor inválido nunca se interpreta como medición real en la automatización.

## 6. Diagnóstico RS485

`GET /api/v1/rs485`: baudrate, paridad, stop bits, TX, RX, CRC errors, timeouts,
dispositivos encontrados. Herramienta de lectura en `GET /api/v1/modbus`.

## 7. Salud y contadores de reinicio

- `GET /api/v1/health`: heartbeat por tarea (`automation`, `loop`), stack
  high-water-mark, `free_heap`/`min_free_heap` y uptime.
- `GET /api/v1/boot`: contadores persistidos en NVS — `boot_count`,
  `watchdog_count`, `brownout_count`, `panic_count`, `soft_reset_count`,
  `ota_count`, `factory_count` — más la causa del último reinicio.
