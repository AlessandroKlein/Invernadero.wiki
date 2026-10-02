# Evolución (V8 / V9 / V10)

> **Tipo:** Roadmap | **Estado:** En desarrollo | **Fecha:** 2026-10-02

Roadmap derivado de las secciones 201–286 del `README.md`. El objetivo final es que
el firmware deje de representar **una instalación** y pase a representar
**una plataforma** (estilo Tasmota, pero agrícola).

```
FIRMWARE        → "qué puede hacer"     (capacidades)
CONFIGURACIÓN   → "qué hardware hay"    (instalación)
AUTOMATIZACIÓN  → "qué debe hacer"      (comportamiento)
```

## V8 — Motor de configuración

- Configuration Engine, Hardware Manager, Bus Manager (I²C/SPI/UART/1-Wire/GPIO).
- GPIO/expansores configurables: 74HC595, 74HC165, MCP23017/MCP23S17.
- Registro de sensores/actuadores, catálogo de sensores, sensor genérico.
- Motor de reglas configurable, variables y variables calculadas (VPD).
- Almacenamiento LittleFS + SD (SPI), W5500 Ethernet, ADC manager (MCP3008/3208/ADS8688).
- Import/export, plantillas, clonado de dispositivos, multi-board (ESP32/S2/S3/C3/C5/C6).
- Información del dispositivo, reinicio seguro, health check.

## V9 — Protocolos industriales

- Modbus RTU general, descubrimiento RS485, provisioning/commissioning (DEVICE_UID).
- Sensores industriales (pH/EC/ORP/DO/...), perfiles Modbus.
- Estación meteorológica externa (REST/MQTT/Modbus), gateway RS485.
- CAN Bus (TWAI + transceptor SN65HVD23X): abstracción `CanManager` preparada.

## V10 — Servidor central

- PostgreSQL + API + dashboard multinvernadero (implementado en `server/`).
- MQTT broker + worker, Device Shadow, usuarios/roles/auditoría (implementado).
- OTA central por botón: subir `.bin` + disparar por MQTT + rollback (implementado).
- OTA por grupos/piloto (pendiente).

## Estado actual

| Área | Estado |
|------|--------|
| Firmware de campo (sensores/actuadores/control/red/OTA) | ✅ v3.17.0 |
| Servidor central (PHP+PostgreSQL+MQTT+dashboard) | ✅ entregado |
| Estación meteorológica externa (HTTP + JSON configurable) | ✅ implementado |
| OTA central por botón (upload + trigger + rollback) | ✅ implementado |
| V8 base (BusManager, HardwareManager, ModuleRegistry, CapabilityRegistry, Sensor/ActuatorRegistry) | ✅ implementado |
| Registros V8 por REST + token de API + health monitor + contadores de reinicio | ✅ implementado |
| Partición de 8 MB (margen para V8/V9) | ✅ implementado |
| División de tareas FreeRTOS (SensorTask + ControlTask) | ✅ implementado |
| V8.1: `SpiManager`, `ShiftRegister165` (74HC165), `Mcp23s17`, `AdcManager` | ✅ implementado |
| V8.4: `StorageManager` (LittleFS/SPIFFS) | ✅ implementado |
| V9: `ModbusProfileRegistry` (perfiles + instancias + provisioning) | ✅ implementado |
| CAN/TWAI (`CanManager` + capa de aplicación de nodos) | ✅ implementado |
| Logger estructurado + EventBus + Scheduler por capacidades | ✅ v3.11.0 |
| SD (backend de `StorageManager`) | ✅ v3.11.0 |
| Tipos de configuración por capas (`ConfigLayer`) | ✅ v3.11.0 |
| Multi-board (ESP32/S2/S3/C3/C6) + página `/pins` | ✅ v3.12.0 |
| Interfaz WiFi/Ethernet intercambiable (W5500): conexión + MQTT | ✅ v3.13.0 |
| Configuración por capas: `schema_version` + migraciones + merge profundo | ✅ v3.14.0 |
| Servidor: rate limiting + CORS configurable + Store & Forward (`sequence_id`) | ✅ rama `server` |
| HTTP/OTA sobre Ethernet (HTTPClient solo acepta WiFiClient) | ⚠️ bloqueado |

> **Nota:** el roadmap V8/V9/V10 es la **visión de evolución** del proyecto
> (secciones 201–286 del `README.md`). Lo ya implementado está marcado con ✅; lo
> marcado con ❌ son hitos futuros, no funcionalidades rotas.

Ver el detalle completo y las dudas en `docs/DUDAS-Y-DECISIONES.md`.
