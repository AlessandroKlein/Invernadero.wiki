# Hardware y pines

> **Tipo:** Embebidos | **Estado:** Estable | **Fecha:** 2026-10-02

## 1. Mapa de pines por defecto

Definido en `include/core/PinMap.hpp`. Modificable sin tocar la lógica.

| Función | GPIO | Tipo / Notas |
|---------|------|--------------|
| I²C SDA | 21 | Bus de sensores |
| I²C SCL | 22 | Bus de sensores |
| 74HC595 DATA (MOSI) | 23 | Salidas expansor |
| 74HC595 CLOCK (SCLK) | 18 | Salidas expansor |
| 74HC595 LATCH | 5 | Salidas expansor |
| 1-Wire (DS18B20) | 4 | Pull-up 4,7 kΩ a 3,3 V |
| Caudalímetro (pulsos) | 34 | Solo entrada |
| Pluviómetro (pulsos) | 35 | Solo entrada |
| Anemómetro (pulsos) | 36 | Solo entrada |
| Tanque TRIG (ultrasónico) | 25 | Salida |
| Tanque ECHO (ultrasónico) | 26 | Entrada |
| Flotador nivel bajo | 32 | Entrada pull-up |
| Flotador nivel alto | 33 | Entrada pull-up |
| Parada de emergencia | 27 | Entrada pull-up |
| RS485 RX | 16 | UART (RO) |
| RS485 TX | 17 | UART (DI) |
| RS485 DE/RE | 14 | Control de dirección |

## 2. Direcciones I²C

| Dispositivo | Dirección |
|-------------|-----------|
| SHT31 | 0x44 |
| AHT20 | 0x38 |
| ADS1115 | 0x48 (A0..A2 = 0x48..0x4B) |
| BH1750 | 0x23 |
| SCD40/SCD41 | 0x62 |
| MCP23017 #1 | 0x20 (A0=A1=A2=0) |
| MCP23017 #2 | 0x21 (A0=1) |

## 3. Tipos de conexión

- **I²C**: SHT31, AHT20, ADS1115, BH1750, SCD4x, MCP23017 (SDA=21, SCL=22).
- **SPI (bit-bang para 74HC595)**: DATA=23, CLOCK=18, LATCH=5; 4 registros = 32 salidas.
- **1-Wire**: DS18B20 en GPIO 4, con una única resistencia de 4,7 kΩ común a todos.
- **ADC externo**: ADS1115 (16 bits, 4 canales) para humedad de suelo y pH/EC analógicos.
- **GPIO (pulsos)**: caudal, lluvia y viento en GPIO 34/35/36 (solo entrada).
- **GPIO (seguridad)**: flotadores y parada de emergencia con pull-up interno.
- **RS485/Modbus RTU**: Serial1 (RX=16, TX=17) + DE/RE=14 (SP3485/MAX485/ADM2483).
- **CAN/TWAI (V9)**: requiere transceptor externo **SN65HVD230/231/232** conectado a
  TX/RX; los pines se asignan por instalación (driver `CanManager`).

## 4. Separación eléctrica

| Nivel | Uso |
|-------|-----|
| 3,3 V | Lógica ESP32 |
| 5 V | Sensores/módulos compatibles |
| 12/24 V | Válvulas y actuadores DC |
| 230 V AC | Bombas, motores, calefacción, iluminación |

La etapa de potencia debe mantenerse físicamente separada de la lógica y usar
drivers (MOSFET/SSR/relé), protección flyback para cargas inductivas y fusibles.
