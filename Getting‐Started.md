# Getting Started

Guía rápida para preparar tu entorno, inspeccionar la PCB ensamblada y realizar la primera prueba funcional de **SwimCore Rev 1.0**.

## 1. Requisitos previos
* **Hardware:** PCB SwimCore ensamblada, batería LiPo 3.7 V (130 mAh), módulo TP4056 USB-C, cable USB-C de datos y multímetro.
* **Software:** Arduino IDE con soporte para ESP32 (`XIAO_ESP32S3`) y librerías `Adafruit SSD1306` / `Adafruit GFX`.

## 2. Inspección eléctrica previa al encendido (Sin batería ni USB)
Antes de energizar la placa por primera vez, verifica con el multímetro en modo continuidad:
1. No existe cortocircuito entre **`VBAT` y `GND`** (puedes medir directamente en `TESTP`).
2. No existe cortocircuito entre **`3V3` y `GND`**.
3. La polaridad de la pantalla OLED física coincide con `U5` (`Pin 1 = GND`, `Pin 2 = VCC_IN`).
4. Los diodos `D4` y `D5` tienen la banda del cátodo orientada según el esquemático.

## 3. Primera prueba de encendido
1. Con **`J_SW` apagado**, conecta el XIAO ESP32-S3 por USB-C y carga el firmware de prueba.
2. Verifica que la pantalla OLED muestre la cuenta regresiva de 10 segundos y el cronómetro.
3. Desconecta el USB-C, conecta la batería LiPo al TP4056 y enciende **`J_SW`**.
4. Mide en `TESTP` que `VBAT` esté entre $3.6\text{ V}$ y $4.2\text{ V}$, y verifica que el motor vibre sin reiniciar la pantalla OLED.