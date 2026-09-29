# Evolución (V8 / V9 / V10)

> **Tipo:** Roadmap | **Estado:** Planificación | **Fecha:** 2026-09-28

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

## V10 — Servidor central

- PostgreSQL + API + dashboard multinvernadero (implementado en `server/`).
- MQTT broker + worker, Device Shadow, OTA central por grupos, usuarios/roles/auditoría.

## Estado actual

| Área | Estado |
|------|--------|
| Firmware de campo (sensores/actuadores/control/red/OTA) | ✅ v3.6.0 |
| Servidor central (PHP+PostgreSQL+MQTT+dashboard) | ✅ entregado |
| Estación meteorológica externa (HTTP + JSON configurable) | ✅ implementado |
| V8 config engine (Tasmota-like) | ❌ pendiente |
| V9 Modbus/provisioning (resto) | ❌ pendiente |

Ver el detalle completo y las dudas en `docs/DUDAS-Y-DECISIONES.md`.
