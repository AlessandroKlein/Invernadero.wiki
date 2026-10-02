# Plataforma modular de automatización de invernadero (ESP32)

Sistema electrónico modular para supervisión, automatización y control de
invernaderos mediante **ESP32**, configurable íntegramente por **interfaz web**,
sin necesidad de recompilar el firmware.

> **Tipo:** Embebidos (ESP32) | **Estado:** En desarrollo | **Firmware:** v3.17.0 | **Hardware:** rev0

## ¿Qué es, en palabras simples?

Es un **sistema para que un invernadero se cuide solo**. Un aparato pequeño (el
**ESP32**) lee los **sensores** (temperatura, humedad del suelo, luz...) y enciende o
apaga los **actuadores** (bomba, válvula, ventilador, luz) según reglas que el usuario
configura desde una **página web**, sin programar.

Puede funcionar **solo** (cada invernadero con su web local) o **conectado a un
servidor central** que supervisa muchos invernaderos a la vez, guarda historiales y
permite **actualizar el firmware por WiFi** (OTA). Si se corta Internet, el invernadero
sigue funcionando igual.

Para entender cualquier término técnico, ver [Glosario](Glosario).

## Características principales

- **Firmware único** para cualquier instalación (interior/exterior, con o sin CO₂, pH, EC, techo, etc.).
- **Configuración no volátil** (NVS/JSON) editable por API REST y página web.
- **Autonomía total**: el ESP32 controla localmente aunque no haya servidor ni Internet.
- **API REST** (`/api/v1/...`), **WebSocket** en tiempo real y **MQTT**.
- **OTA** con doble partición y rollback.
- **Multiprotocolo**: I²C, SPI, 1-Wire, ADC, GPIO, RS485/Modbus RTU, CAN/TWAI.
- **Plataforma configurable (V8)**: `BusManager`, `HardwareManager`, `ModuleRegistry`,
  `CapabilityRegistry` y catálogos de sensores/actuadores, expuestos por REST.
- **V8.1/V9**: `SpiManager`, 74HC165, MCP23S17, ADC, `StorageManager` (LittleFS/SPIFFS),
  perfiles Modbus y capa de aplicación CAN.
- **Tareas FreeRTOS**: adquisición (`SensorTask`) y control (`ControlTask`) separadas.
- **Token de API** para autorizar control desde el servidor central.
- **Salud y observabilidad**: health monitor por tareas, contadores de reinicio,
  logger estructurado, bus de eventos y scheduler.
- **Multi-board**: un único código para ESP32 / S2 / S3 / C3 / C6 (PlatformIO).
- **Página de pines** (`/pins`): mapa de pines accesible solo desde la IP del dispositivo.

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
- [Mejoras y roadmap](Mejoras)
- [Documentación y wiki (estándar)](Documentacion)
- [Compilación y flasheo](Compilacion)
- [Glosario (lenguaje simple)](Glosario)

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
- Decisiones de arquitectura: `docs/DUDAS-Y-DECISIONES.md` → [wiki](Decisiones-de-arquitectura).
- Mejoras y roadmap: `docs/MEJORAS.md` → [wiki](Mejoras).
- Manifest de firmware: `firmware_manifest.json`.
