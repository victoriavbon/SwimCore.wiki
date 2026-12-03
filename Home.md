# SwimCore Wiki

**SwimCore (`SWM-S3-ICM-R10`) · Rev 1.0** — Dispositivo *wearable* compacto para monitoreo y conteo automático de vueltas en natación, desarrollado en la materia de **Diseño de PCBs** en la **Universidad Anáhuac Querétaro**.

SwimCore integra un microcontrolador **Seeed Studio XIAO ESP32-S3**, una unidad de medición inercial (IMU) de 6 ejes **ICM-42670-P**, una pantalla **OLED de 0.96"** y un **motor háptico de vibración** sobre una PCB personalizada de 2 capas ($46 \times 29\text{ mm}$). El sistema cuenta vueltas de 25 metros, calcula distancia y cronómetro en tiempo real, y emite alertas táctiles al completar cada bloque de 250 metros.

---
## Demostración de funcionamiento
--- 
https://github.com/user-attachments/assets/f40a49a0-d312-4148-a2ab-2b668dccf6d0
---

> **¿Nuevo aquí?** Revisa la guía de [Getting Started](Getting-Started) · Explora el [Hardware](Hardware) · Consulta los [Manuals](Manuals)

---

## Contenido de la Wiki

| # | Sección | Descripción |
| :---: | :--- | :--- |
| 1 | **[Getting Started](Getting-Started)** | Contenido del sistema, preparación de Arduino IDE y primera prueba |
| 2 | **[Hardware](Hardware)** | Recorrido de la placa, diagrama de bloques, árbol de potencia, pinout, archivos de diseño y BOM completo |
| 3 | **[Manuals](Manuals)** | Guía de Inicio Rápido, Manual de Usuario y Guía de Firmware |
| 4 | **[FAQ](FAQ)** | Preguntas frecuentes y diagnóstico de fallos comunes |
| 5 | **[Resources](Resources)** | Hojas de datos, enlaces de proveedores y herramientas de software |

---

## Características Clave

| Característica | Especificación SwimCore (Rev 1.0) |
| :--- | :--- |
| **Microcontrolador** | Seeed Studio **XIAO ESP32-S3** (Xtensa Dual-Core LX7, USB-C) |
| **Sensor Inercial (IMU)** | TDK InvenSense **ICM-42670-P** (Acelerómetro + Giroscopio de 6 ejes, I²C + Interrupción `INT1`) |
| **Pantalla** | OLED 0.96" monocromática $128 \times 64$ (**HS96L03W2C03** / `DM-OLED096-636`, I²C) |
| **Actuador Háptico** | Motor vibrador plano tipo moneda de 8 mm (3 V), controlado por transistor NPN **MMBT2222A** |
| **Alimentación** | Batería LiPo 3.7 V · 130 mAh (0.48 Wh) + módulo cargador **TP4056 USB-C** |
| **Monitoreo de Batería** | Divisor resistivo ($100\text{ k}\Omega / 100\text{ k}\Omega$) filtrado con $100\text{ nF}$ hacia `D1` (ADC) |
| **PCB** | $46 \times 29\text{ mm}$ · 2 capas · Tecnología mixta (SMD 1206/SOT-23/SOD-123/LGA-14 + headers THT) |
| **Carcasa** | *En desarrollo (diseño hermético IP67 pendiente de integración)* |

---

## Arquitectura del Sistema

```mermaid
flowchart LR
    BAT[Batería LiPo 3.7V 130mAh] --> CHG[TP4056 USB-C]
    CHG --> SW[Switch J_SW]
    SW -->|VBAT| XIAO[XIAO ESP32-S3]
    SW -->|VBAT| DIV[Divisor 100k/100k]
    DIV -->|ADC_BAT / D1| XIAO
    SW -->|VBAT via D4| MOT[Motor Vibrador 3V]
    XIAO -->|MOTOR_CTRL / D3| Q2[Driver MMBT2222A]
    Q2 --> MOT
    XIAO -->|3V3 + I2C D4/D5| IMU[ICM-42670-P]
    IMU -->|IMU_INT / D2| XIAO
    XIAO -->|3V3 + I2C D4/D5| OLED[OLED 0.96 I2C]
```

---

## Créditos y Contacto

* **Autora:** Victoria Valenzuela Bon
* **Institución:** Universidad Anáhuac Querétaro — Diseño de PCBs
* **Correo:** [victoria.valenzuela@anahuac.mx](mailto:victoria.valenzuela@anahuac.mx)