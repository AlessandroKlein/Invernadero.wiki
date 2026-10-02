# Decisiones de arquitectura

> Documento oficial de decisiones del proyecto. Las dudas abiertas quedaron
> **cerradas** en la versión consolidada de `docs/DUDAS-Y-DECISIONES.md`.

- **Documento fuente:** [`docs/DUDAS-Y-DECISIONES.md`](https://github.com/AlessandroKlein/Invernadero/blob/main/docs/DUDAS-Y-DECISIONES.md)
- **Estado:** Cerrado · **Fecha:** 2026-10-02

## Principio rector

> **El servidor administra y coordina. El ESP32 controla y protege.**
> El servidor puede desaparecer; el invernadero **no** debe dejar de funcionar.

## Separación de ramas

| Rama | Contenido |
|------|-----------|
| `main` | Firmware PlatformIO (ESP32) |
| `server` | Servidor central (PHP + PostgreSQL + MQTT) |

## Decisiones cerradas (resumen)

1. **Retención de históricos:** PostgreSQL particionado por mes + agregación progresiva + retención configurable.
2. **Variables calculadas (VPD, …):** cálculo local (automatización) + central (históricos/análisis).
3. **Sunrise/sunset:** `latitude`/`longitude`/`elevation`/`timezone` por invernadero; cálculo local.
4. **Estación meteorológica:** `WeatherManager` con fuentes REST / MQTT / Modbus.
5. **AP de configuración:** `INVERNADERO-XXXXXX` + contraseña almacenada (no derivada de MAC).
6. **Escaneo WiFi:** implementar en la web local (prioridad V8).
7. **Autenticación local:** obligatoria + hardware avanzado protegido (ADMIN + PIN/botón).
8. **TLS:** HTTP local inicialmente; TLS obligatorio para comunicación remota de producción.
9. **MQTT:** discovery automático sí; alta como dispositivo confiable solo tras aprobación/provisioning.
10. **Contraseñas/2FA:** bcrypt/Argon2 + RBAC + arquitectura preparada para TOTP; sin OAuth en V1.
11. **Offline-first:** invariante del sistema.
12. **Device Shadow:** `desired` / `reported` / `actual`.
13. **Configuración de hardware:** autoridad local (solo lectura en el servidor).
14. **Import/export:** separación clonable / no clonable.
15. **Configuración versionada:** `schema_version` + migraciones.
16. **OTA:** manifest por plataforma (targets) + validación de compatibilidad.
17. **PCNT:** migrar contadores de pulsos a `PulseCounterManager` (caudal/lluvia/anemómetro).
18. **CAN/TWAI:** preparar `BusManager`/`CanManager`; CAN no es requisito de V8 y requiere transceptor externo (SN65HVD23X).
19. **Sistema de módulos:** `ModuleRegistry` en firmware/servidor/frontend (instalado/habilitado/deshabilitado/versión/dependencias/capacidades).
20. **Token de API:** token persistente en NVS para autorizar control desde el servidor central (rotación/revocación desde la web).

## Invariantes del sistema

1. El dispositivo funciona sin servidor.
2. El servidor nunca es necesario para una función automática crítica.
3. Toda configuración importante se almacena localmente.
4. El servidor mantiene copia de la configuración.
5. Las configuraciones tienen versión.
6. Las actualizaciones se pueden revertir.
7. Los sensores se agregan sin modificar la lógica principal.
8. RS485 es un bus industrial general (no solo pH).
9. Modbus usa perfiles configurables.
10. Identidad permanente independiente de la dirección Modbus.
11. Ethernet y WiFi son interfaces intercambiables.
12. La web local permite recuperar/mantener el dispositivo sin servidor.
13. El servidor administra múltiples dispositivos e instalaciones.
14. La automatización se ejecuta localmente.
15. Las comunicaciones son una capa independiente de la lógica de control.

El detalle completo (justificación, ejemplos JSON e impacto en la implementación)
está en el documento fuente del repositorio.
