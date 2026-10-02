# OTA y actualización

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-10-02

## 1. Actualización OTA

- ArduinoOTA (hostname configurado, por defecto `invernadero`).
- Doble partición (app0/app1) → rollback automático si el firmware nuevo no arranca.
- Al finalizar la OTA se confirma el firmware (`esp_ota_mark_app_valid_cancel_rollback`).

## 2. Tabla de particiones

En `partitions/`:

| Archivo | Flash | app0/app1 | SPIFFS |
|---------|-------|-----------|--------|
| `default.csv` | 4 MB | 1,25 MB c/u | 1,375 MB |
| `default_8MB.csv` | 8 MB | 3,19 MB c/u | 1,5 MB |
| `default_16MB.csv` | 16 MB | 6,25 MB c/u | 3,375 MB |

Referenciada en `platformio.ini` con `board_build.partitions = partitions/default_8MB.csv`
(8 MB, por defecto). Para 4 MB usar `default.csv`; para 16 MB usar `default_16MB.csv`.

> Nota: con la partición de 8 MB el firmware actual ocupa ~35 % de la app,
> dejando margen para V8/V9.

## 3. Manifest de firmware

`firmware_manifest.json` (alojado en GitHub) para actualización controlada:

```json
{
  "project": "Invernadero",
  "channel": "stable",
  "version": "3.9.0",
  "release_date": "2026-09-29",
  "firmware_url": "https://.../firmware.bin",
  "sha256": "...",
  "release_notes_url": "https://...",
  "min_bootloader": "1.0.0",
  "min_hardware": "rev0",
  "hardware_profile": "ESP32-GH-V1",
  "config_schema": 1,
  "protocol": 1
}
```

## 4. Canales de actualización

`stable` (por defecto), `beta`, `development` (campo `update_channel`).

## 5. Proceso de rollback

```
Descarga → Verificación SHA-256 → Instalación → Reinicio →
Boot de prueba → Health Check → OK=CONFIRMAR / ERROR=ROLLBACK
```

Nunca se considera exitosa una actualización solo por haberse descargado.

## 6. OTA desde el servidor central (botón)

El dashboard del servidor central tiene una vista **Firmware** que permite actualizar
dispositivos con un clic, **sin perder configuración ni datos**:

1. **Subir firmware**: `POST /api/v1/firmware/upload` (multipart: `file`, `version`,
   `channel`, `hardware_profile`). Guarda el `.bin` en `public/firmware/`, calcula el
   **SHA-256** y lo registra en `firmware_versions`.
2. **Actualizar dispositivo**: `POST /api/v1/devices/{id}/ota` (`{"version":"..."}`)
   crea un `ota_job` y publica el comando MQTT:
   ```json
   { "type": "ota", "version": "3.9.0", "url": "http://<host>/firmware/3.9.0.bin", "sha256": "..." }
   ```
3. El ESP32 recibe el comando en `greenhouse/{id}/cmd`, descarga el `.bin`
   (`OtaManager::applyFromUrl`), **verifica el SHA-256** y lo instala en la partición
   OTA inactiva.
4. **Configuración (NVS)** y **datos (SPIFFS)** viven fuera de las particiones de app,
   por lo que se preservan. Si el firmware nuevo no arranca, el bootloader **revierte**
   automáticamente a la partición anterior.
