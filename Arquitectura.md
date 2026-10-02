# Arquitectura

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-10-02

## 1. Descripción general

El sistema separa tres conceptos (principio fundamental del diseño):

- **Hardware disponible**: sensores y actuadores que el firmware sabe manejar.
- **Hardware habilitado**: los que realmente tiene una instalación (se activan por web).
- **Funciones automáticas**: reglas (clima, riego, iluminación, techo, seguridad) que usan esos elementos.

El mismo firmware se adapta por configuración a instalaciones pequeñas o grandes.

## 2. Arquitectura de niveles

```
                SERVIDOR CENTRAL  (opcional)
                      │
             HTTPS / MQTT / API
                      │
                   ESP32        ← controlador de campo autónomo
                      │
        ┌─────────────┼─────────────┐
        │             │             │
    Sensores      Actuadores     Red local
   (I²C/1-Wire/   (74HC595/      (Web + API +
    ADC/GPIO/      MCP23017/      WebSocket +
    RS485)         MOSFET/Relé)   MQTT)
```

El ESP32 continúa funcionando si el servidor central o la red desaparecen.

## 3. Módulos del firmware

```
src/main.cpp                    → cableado + tarea de automatización (FreeRTOS)
include/ y src/
  core/      Types, PinMap, Version, PlatformTypes (V8),
             CapabilityRegistry, ModuleRegistry
  config/    ConfigManager (NVS/JSON, versionado + rollback + token de API), Defaults
  storage/   History (buffer circular), StorageManager (LittleFS/SPIFFS)
  hardware/  BusManager, HardwareManager (V8), CanManager (CAN/TWAI + nodos),
             SpiManager, AdcManager, ShiftRegister595/165, Mcp23017/23s17,
             ModbusRtu (RS485)
  sensors/   SHT31/AHT20, DS18B20, ADS1115, BH1750, SCD4x, caudal, tanque,
             lluvia, viento, pH, EC + SensorManager + SensorRegistry (V8) +
             ModbusProfileRegistry (V9)
  actuators/ ActuatorManager (roles + jerarquía de seguridad) + ActuatorRegistry (V8)
  control/   Climate, Irrigation, Lighting, Roof, Safety
  network/   NetworkManager (WiFi/AP/mDNS/NTP), MqttManager
  api/       RestApi (REST), WebSocketServer
  system/    Watchdog, HealthMonitor, BootCounters, OtaManager, Diagnostics, Device
  web/       WebAssets (interfaz embebida)
```

## 4. Tareas FreeRTOS

```text
Core 0 — SensorTask (prio 3) → leer sensores (escribe slots protegidos)
         ControlTask (prio 2) → seguridad + controladores + salidas
Core 1 — loop()               → red, MQTT, API, WebSocket, OTA (comunicación)
```

La adquisición y el control corren en tareas separadas con un semáforo
sensor→control; los accesores de `SensorManager` están protegidos (sin carrera de
datos). La comunicación (que puede tardar segundos) nunca bloquea la adquisición.
Ambas tareas están suscritas al watchdog y reportan heartbeat al `HealthMonitor`;
los contadores de reinicio quedan en NVS (`BootCounters`).

## 5. Jerarquía de control

```
EMERGENCIA → SEGURIDAD → MANUAL → AUTOMÁTICO → PROGRAMACIÓN
```

Un comando manual nunca puede saltarse un interlock de seguridad (p. ej. bombear
con el tanque vacío).

## 6. Principio de abstracción

Los controladores usan `SensorManager` (magnitudes tipadas) y `ActuatorManager`
(funciones/roles), nunca drivers físicos. Cambiar SHT31 por AHT20 no modifica la
climatización.

## 7. Prioridad de control

1. Seguridad · 2. Protección de hardware · 3. Manual local de emergencia ·
4. Automatización local · 5. Programaciones · 6. Comandos del servidor ·
7. Comandos remotos no críticos.
