# Plataforma modular de automatización de invernadero (ESP32)

Sistema electrónico modular para supervisión, automatización y control de
invernaderos mediante **ESP32**, configurable íntegramente por **interfaz web**,
sin necesidad de recompilar el firmware.

> **Tipo:** Embebidos (ESP32) | **Estado:** En desarrollo | **Firmware:** v3.6.0 | **Hardware:** rev0

## Características principales

- **Firmware único** para cualquier instalación (interior/exterior, con o sin CO₂, pH, EC, techo, etc.).
- **Configuración no volátil** (NVS/JSON) editable por API REST y página web.
- **Autonomía total**: el ESP32 controla localmente aunque no haya servidor ni Internet.
- **API REST** (`/api/v1/...`), **WebSocket** en tiempo real y **MQTT**.
- **OTA** con doble partición y rollback.
- **Multiprotocolo**: I²C, SPI, 1-Wire, ADC, GPIO, RS485/Modbus RTU.

## Índice

- [Arquitectura](Arquitectura)
- [Decisiones de arquitectura](Decisiones-de-arquitectura)
- [Hardware y pines](Hardware-y-Pines)
- [Materiales](Materiales)
- [Sensores](Sensores)
- [Estación meteorológica](Estacion-meteorologica)
- [Actuadores y salidas](Actuadores-y-Salidas)
- [Configuración](Configuracion)
- [Variables modificables](Variables-Modificables)
- [API REST](API-REST)
- [MQTT y WebSocket](MQTT-y-WebSocket)
- [Identidad y estados](Identidad-y-Estados)
- [OTA y actualización](OTA-y-Actualizacion)
- [Servidor central](Servidor-central)
- [Frontend (style guide)](Frontend)
- [Evolución (V8/V9/V10)](Evolucion)
- [Compilación y flasheo](Compilacion)

## Acceso rápido

| Servicio | Dirección |
|----------|-----------|
| Web local | `http://invernadero.local` (o IP del ESP32) |
| API REST | `http://<IP>/api/v1/...` (puerto 80) |
| WebSocket | `ws://<IP>:81/ws` |
| AP de configuración | `Invernadero-AP` / contraseña `invernadero` |
| OTA (ArduinoOTA) | hostname configurado (por defecto `invernadero`) |

## Repositorio

- Código: https://github.com/AlessandroKlein/Invernadero
- Especificación completa: `README.md` (286 secciones).
- Servidor central: rama `server` (PHP + PostgreSQL + MQTT).
- Frontend (style guide): `docs/frontend-preview.html` (rama `main`) → [wiki](Frontend).
- Decisiones de arquitectura: `docs/DUDAS-Y-DECISIONES.md` (v2.0) → [wiki](Decisiones-de-arquitectura).
- Manifest de firmware: `firmware_manifest.json`.
