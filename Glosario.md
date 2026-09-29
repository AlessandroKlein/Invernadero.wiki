# Glosario

> **Tipo:** Referencia | **Estado:** Estable | **Fecha:** 2026-09-29

Explicación en lenguaje simple de los términos usados en el proyecto. No hace falta
saber programar para entenderlos.

## Conceptos generales

- **Invernadero inteligente**: invernadero donde sensores y actuadores se conectan a un
  controlador (ESP32) que decide solo cuándo regar, ventilar, iluminar, etc.
- **Firmware**: el programa que corre dentro del ESP32. Es el "cerebro" del dispositivo.
- **Servidor central**: computadora que supervisa y administra muchos invernaderos a la vez.
- **Dashboard**: la pantalla web donde se ven y controlan los datos.

## El controlador (ESP32)

- **ESP32**: microcontrolador (una computadora pequeña) que lee sensores y activa actuadores.
- **GPIO / pin**: las "patitas" del ESP32 donde se conectan cables.
- **NVS**: memoria que guarda la configuración aunque se corte la energía.

## Sensores (lo que "siente")

- **Sensor**: dispositivo que mide algo (temperatura, humedad, luz...).
- **SHT31**: sensor de temperatura y humedad ambiente.
- **DS18B20**: sensor de temperatura que se puede sumergir (agua, suelo).
- **Humedad de suelo capacitiva**: mide la humedad de la tierra.
- **BH1750**: mide la luz (lux).
- **CO₂**: dióxido de carbono (gas que usan las plantas).
- **pH**: acidez del agua (importante en hidroponía).
- **EC**: conductividad eléctrica (cantidad de nutrientes en el agua).

## Actuadores (lo que "hace")

- **Actuador**: dispositivo que ejecuta una acción (bomba, válvula, ventilador, luz).
- **Relé / MOSFET / SSR**: "interruptores" que encienden/apagan cargas de potencia.
- **PWM**: forma de regular intensidad (p. ej. velocidad de un ventilador de 0 a 100 %).

## Comunicación

- **WiFi / Ethernet**: formas de conectar el dispositivo a la red.
- **MQTT**: protocolo simple para enviar mensajes entre dispositivos (como un chat).
- **API / REST**: forma estándar de pedir datos o enviar órdenes por la web.
- **WebSocket**: conexión permanente para datos en tiempo real.
- **Broker MQTT**: el "servidor de mensajes" que reparte los mensajes MQTT.
- **Tópico (topic)**: "canal" de MQTT (p. ej. `greenhouse/GH001/sensors`).

## Buses (cómo se conectan los sensores)

- **I²C**: bus de 2 cables para conectar varios sensores.
- **SPI**: bus rápido para chips (pantallas, expansores).
- **1-Wire**: bus de 1 cable (sensores DS18B20).
- **RS485 / Modbus RTU**: bus industrial para sensores profesionales (pH, EC) a larga distancia.

## Actualización

- **OTA**: actualizar el firmware por WiFi, sin conectar cables.
- **Rollback**: si la actualización falla, volver automáticamente a la versión anterior.
- **SHA-256**: "huella digital" de un archivo para verificar que no está dañado.

## Seguridad

- **JWT**: "pase de entrada" digital para usar la API del servidor.
- **RBAC**: sistema de roles y permisos (cada usuario ve y hace solo lo permitido).
- **Autenticación**: comprobar quién es el usuario antes de darle acceso.
