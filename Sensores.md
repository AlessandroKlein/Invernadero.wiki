# Sensores

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-09-28

Todos los sensores son opcionales y se habilitan por configuración. Un sensor no
instalado nunca aparece como error en la web: se distingue entre
**NO INSTALADO / DESHABILITADO / SIN COMUNICACIÓN / ERROR / VÁLIDO / FUERA DE RANGO**.

## 1. Temperatura y humedad (SHT31 / AHT20)

- **SHT31**: I²C (0x44), ±0,2 °C / ±2 %RH, 0–100 %RH, 2,4–5,5 V.
- **AHT20** (alternativa económica): I²C (0x38).
- Abstracción `TempHumSensor` → las reglas no dependen del modelo físico.

## 2. DS18B20 (1-Wire)

- Bus en GPIO 4 con **una** resistencia de 4,7 kΩ común a todos (a 3,3 V).
- Múltiples sensores en el mismo bus (agua, tanque, sustrato, tuberías, exterior).
- ±0,5 °C entre -10 y 85 °C.

## 3. Humedad de suelo (capacitivo + ADS1115)

- ADS1115: 16 bits, 4 canales (A0..A3 → zona 1..4).
- Lecturas **no** son % universal: se calibran por zona (seco/húmedo).
- Ejemplo: lectura seca 2850 / húmeda 1450 → 0 % = seco, 100 % = húmedo de calibración.

## 4. Iluminación (BH1750)

- I²C (0x23), lux. Entrada genérica `LightSensor`.
- Se diferencia **lux** de **PPFD** (no asumir lux = PPFD).

## 5. CO₂ (SCD40/SCD41) — opcional

- I²C (0x62). Se activa/desactiva toda la lógica relacionada desde la configuración.

## 6. Nivel del depósito

- **Continuo**: ultrasónico impermeable (TRIG=25, ECHO=26).
- **Seguridad**: flotadores FLOAT_LOW (32) y FLOAT_HIGH (33).

## 7. Caudal (pulsos)

- Caudalímetro con salida por pulsos en GPIO 34 (con optoacoplador a 3,3 V).
- Calcula L/min, L/h y litros acumulados. Protege la bomba (sin caudal → parada).

## 8. Lluvia y viento (pulsos)

- Pluviómetro en GPIO 35 (mm acumulados) y anemómetro en GPIO 36 (km/h).
- Usados por el techo: cierre por lluvia / cierre por viento.

## 9. pH

- **Analógico** (DFRobot SEN0161/SEN024) vía ADS1115, con calibración pH 4/7/10.
- **Modbus** (transmisor RS485/Modbus RTU): `slave_id`, registro y escala configurables.
- Siempre con estado válido/no válido (electrodo desconectado, valor imposible).

## 10. EC (conductividad) — opcional

- Prioriza Modbus RTU (µS→mS); admite entrada analógica ADS1115.

## 11. Detección automática de hardware

El firmware detecta SHT31, ADS1115, MCP23017, SCD41, DS18B20 (cantidad). La
detección física **no** habilita funciones peligrosas: la activación requiere
configuración/confirmación.
