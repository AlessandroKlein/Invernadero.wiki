# Materiales

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-09-28

## Control

- ESP32 DevKitC / ESP32 DOIT DevKit V1 / ESP32-WROOM-32 (o ESP32-S3 para PCB definitiva).
- Fuente 5 V adecuada y regulación 3,3 V si corresponde.
- Caja eléctrica.

## Sensores económicos / recomendados

- SHT31 (temperatura/humedad, I²C 0x44).
- DS18B20 (1-Wire, encapsulado inoxidable).
- Sensores capacitivos de humedad de suelo (DFRobot SEN0193 o equivalente).
- ADS1115 (ADC 16 bits, I²C 0x48).
- BH1750 (luz, I²C 0x23).
- Caudalímetro de pulsos (con optoacoplador a 3,3 V).
- Flotadores (nivel bajo/alto).
- Sensor ultrasónico impermeable (nivel continuo de tanque).

## Sensores avanzados (opcionales)

- SCD40/SCD41 (CO₂).
- PAR/PPFD.
- pH (DFRobot SEN0161/SEN024 analógico, o transmisor RS485/Modbus).
- EC (conductividad, Modbus o analógico).
- Anemómetro y pluviómetro.

## Expansión y drivers

- MCP23017 (16 E/S I²C) o MCP23S17 (SPI).
- 74HC595/74HCT595 (registro de desplazamiento, 8 salidas c/u).
- Optoacopladores, MOSFET de nivel lógico, diodos flyback.
- SSR, relés y contactores para cargas de red.
- Transceptor RS485 (SP3485 3,3 V / MAX485 / ADM2483 aislado).

## Actuadores

- Bombas, electroválvulas, ventiladores, extractores.
- Iluminación (LED COB/driver), calefactor, humidificador.
- Motores/actuadores lineales (techo, ventanas) y sistema de sombreado.

## Estrategia precio/prestaciones

- **Económico**: ESP32, SHT31/AHT20, DS18B20, capacitivo, BH1750, ADS1115, MCP23017.
- **Intermedio**: + caudal, nivel, lluvia, viento.
- **Avanzado**: + SCD40/SCD41, PAR, pH, EC.
