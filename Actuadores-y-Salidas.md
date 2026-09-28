# Actuadores y salidas

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-09-28

## 1. Roles soportados

| Rol | Ejemplo |
|-----|---------|
| PUMP | Bomba 1, 2 |
| VALVE | Válvula 1..8 (zonas de riego) |
| FAN / EXTRACTOR | Ventilador 1..3, extractor 1..2 |
| HEATER | Calefacción |
| HUMIDIFIER | Humidificador |
| LIGHT | Iluminación 1..2 |
| WINDOW_OPEN/CLOSE | Ventanas automáticas |
| ROOF_OPEN/CLOSE | Techo automático |
| SHADE_OPEN/CLOSE | Sombreado |
| ALARM | Alarma |

## 2. Expansión de salidas

### 74HC595 / 74HCT595 (daisy-chain)

- 3 pines: DATA (23), CLOCK (18), LATCH (5). Cada registro = 8 salidas.
- 4 registros = 32 salidas (configurable `HC595_COUNT`).
- Salidas digitales ON/OFF o **Soft-PWM** (temporizador).
- Soft-PWM deshabilitado por defecto (estado seguro). Para PWM de alta frecuencia
  usar LEDC en GPIO o controlador dedicado (TLC5947).

### MCP23017 (I²C) / MCP23S17 (SPI)

- 16 E/S configurables, interrupciones INTA/INTB, hasta 8 en el bus (A0..A2).

## 3. Drivers de potencia

El 74HC595 **no** alimenta actuadores: solo da la señal de control.

```
ESP32 → 74HC595 → Driver (MOSFET/SSR/Relé) → Actuador
```

- **Cargas DC**: MOSFET de nivel lógico + diodo flyback (bombas DC, electroválvulas).
- **Cargas de red**: relé/SSR/contactor, con aislamiento y protecciones.

## 4. Estados seguros

Al arrancar/reiniciar, todas las salidas van a estado seguro (OFF salvo estrategia
definida): bomba OFF, válvulas OFF, calefacción OFF. El hardware debe garantizar
que el 74HC595 no active nada durante el arranque.

## 5. Jerarquía de aplicación

`EMERGENCIA > SEGURIDAD > MANUAL > AUTOMÁTICO > PROGRAMACIÓN`. El
`ActuatorManager` resuelve seguridad + orden + tiempos mínimos ON/OFF antes de
escribir al hardware.

## 6. Entradas de seguridad (prioritarias)

EMERGENCY_STOP, TANK_LOW (flotador), PUMP_FAULT, WINDOW_LIMIT_OPEN/CLOSE,
ROOF_LIMIT_OPEN/CLOSE (finales de carrera).
