# ESP32 + Blynk IoT – Control de LED

Este repositorio contiene un ejemplo sencillo de cómo conectar un **ESP32** a **Blynk IoT** para controlar un LED desde la plataforma (app o web dashboard).

## Descripción

- Microcontrolador: ESP32  
- Plataforma IoT: Blynk  
- Función principal: Encender y apagar un LED conectado al pin **GPIO 23** usando el **Pin Virtual V0** en Blynk.

## Diagrama de conexión

![Diagrama de conexión ESP32 - Blynk](conexion_esp32_blynk.png)

- LED en el pin **GPIO 23** del ESP32.
- Resistencia en serie recomendada (220–330 Ω).
- GND del LED al GND del ESP32.

## Requisitos

- **Arduino IDE** (o PlatformIO).
- Placa **ESP32** instalada en el gestor de tarjetas de Arduino.
- Librerías:
  - `Blynk` (Blynk by Volodymyr Shymanskyy)
  - `WiFi.h` (incluida con ESP32)

## Configuración de Blynk

1. Crear un nuevo template en Blynk IoT.
2. Copiar:
   - `BLYNK_TEMPLATE_ID`
   - `BLYNK_TEMPLATE_NAME`
   - `BLYNK_AUTH_TOKEN`
3. Configurar un **Datastream** en Blynk:
   - Tipo: `Virtual Pin`
   - Pin: `V0`
   - Tipo de datos: `Integer` (0/1 o similar).

## Configuración del código

En el archivo `esp32_blynk_led.ino` reemplazar:

```cpp
#define BLYNK_TEMPLATE_ID   "TU_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "TU_TEMPLATE_NAME"
#define BLYNK_AUTH_TOKEN    "TU_BLYNK_AUTH_TOKEN"

char ssid[] = "TU_SSID";
char pass[] = "TU_PASSWORD";
