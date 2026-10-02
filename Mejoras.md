# Mejoras y roadmap técnico

> **Tipo:** Roadmap | **Estado:** En desarrollo | **Fecha:** 2026-10-02
>
> Mejoras identificadas al contrastar Invernadero con el README de
> [SEMA](https://github.com/AlessandroKlein/SEMA) y con las decisiones de
> `docs/DUDAS-Y-DECISIONES.md`. Documento fuente completo:
> [`docs/MEJORAS.md`](https://github.com/AlessandroKlein/Invernadero/blob/main/docs/MEJORAS.md).

## 1. Entregado (v3.9.0 → v3.11.0)

| Mejora | Estado |
|--------|--------|
| Partición de 8 MB (margen de flash para V8/V9) | ✅ |
| Registros V8 por REST (`/modules`, `/buses`, `/hardware`, `/sensors/catalog`, `/actuators/catalog`) | ✅ |
| Token de API generable desde la web (control desde servidor central) | ✅ |
| Health monitor por tareas (heartbeat + stack HWM + heap) | ✅ |
| Contadores de reinicio en NVS (boot/watchdog/brownout/panic/...) | ✅ |
| Watchdog de tareas (suscripción de las tareas) | ✅ |
| División SensorTask/ControlTask con semáforo + accesores protegidos | ✅ v3.10.0 |
| V8.1: `SpiManager`, `ShiftRegister165`, `Mcp23s17`, `AdcManager` | ✅ v3.10.0 |
| V8.4: `StorageManager` (LittleFS/SPIFFS) | ✅ v3.10.0 |
| V9: `ModbusProfileRegistry` + capa de aplicación CAN (nodos) | ✅ v3.10.0 |
| `Logger` estructurado + `EventBus` + `Scheduler` por capacidades | ✅ v3.11.0 |
| SD (backend de `StorageManager`) | ✅ v3.11.0 |
| Tipos de configuración por capas (`ConfigLayer`) | ✅ v3.11.0 |
| W5500 Ethernet (librería SPI + interfaz de red intercambiable) | ❌ pendiente |
| Configuración por capas: merge/migraciones completos | ❌ pendiente |
| Store & Forward + sincronización incremental (`sequence_id`) | ❌ pendiente (servidor) |
| Event Bus + scheduler por capacidades + Store & Forward | ❌ pendiente |

## 2. División de tareas FreeRTOS

El firmware ya separa la carga en dos núcleos:

```text
Core 0 — automationTask → sensores + control + salidas (adquisición/control)
Core 1 — loop()         → red, MQTT, API, WebSocket, OTA (comunicación)
```

Esto garantiza el principio de no bloqueo: la comunicación (que puede tardar
segundos) nunca detiene la adquisición.

**División recomendada (refactor pendiente):**

```text
SensorTask        → leer sensores, publicar snapshot por cola
MeasurementTask   → validar, calcular variables (VPD, ...)
ControlTask       → seguridad + controladores + salidas
StorageTask       → historial local
NetworkTask       → WiFi/Ethernet/mDNS/NTP
CommunicationTask → MQTT publish/subscribe
WebTask           → API REST + WebSocket
```

**Bloqueo actual:** los accesores de `SensorManager` (`temperature()`, ...) leen
sin mutex; separar `SensorTask` de `ControlTask` sin IPC introduciría una carrera
de datos. Requisito previo: snapshot por cola (recomendado) o proteger los getters.

## 3. Token de API (servidor central)

Implementado: `ConfigManager::rotateApiToken()` (token 128 bits en NVS separado),
`requireAuth()` acepta `X-Auth-Token`/`Bearer`, endpoints
`POST /api/v1/token/rotate|revoke`, `GET /api/v1/token/status`, y gestión desde la
web embebida.

Recomendado para el servidor: guardar el token cifrado, añadir scopes mínimos
(`control`, `config`) y rate limiting.

## 4. CAN/TWAI (SEMA §25)

`CanManager` abstrae el periférico TWAI (25k–1M, send/receive, métricas). Requiere
transceptor externo **SN65HVD230/231/232**. Pendiente: pines por instalación,
filtros por CAN ID, timeout/estado de nodos y capa de aplicación.

## 5. RS485 / Modbus (V9)

Pendiente: perfiles Modbus declarativos (`SensorProfile` → `SensorInstance`),
commissioning con Vendor/Product ID y gateway RS485 multi-esclavo.

## 6. Configuración por capas

Pendiente: evolucionar `ConfigManager` hacia
`FACTORY → HARDWARE → DRIVERS → INSTALLATION → AUTOMATION → USER` con
`schema_version` + migraciones.

## 7. Otras mejoras (SEMA)

Autodetección guiada, Event Bus, scheduler por capacidades, Store & Forward con
`sequence_id`, API keys + revocación, rate limiting y CORS.

## 8. Prioridad sugerida

1. Snapshot por cola en `SensorManager` + dividir `SensorTask`/`ControlTask`.
2. Perfiles Modbus declarativos + commissioning (V9).
3. Configuración por capas + migraciones.
4. Event Bus + scheduler por capacidades.
5. Store & Forward + sincronización incremental.
6. Capa de aplicación CAN (tras definir hardware).
