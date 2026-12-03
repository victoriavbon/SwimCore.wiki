# Hardware · Overview

Esta sección documenta la arquitectura electrónica, la distribución física de la placa **SwimCore (`SWM-S3-ICM-R10`)** y sus archivos de manufactura.

| Página | Contenido |
| :--- | :--- |
| **Overview** *(esta página)* | Recorrido de la placa, componentes clave y estado de carcasa |
| **[Block Diagram](Hardware-Block-Diagram)** | Arquitectura funcional, bus I²C y etapa de potencia del motor |
| **[Power](Hardware-Power)** | Árbol de potencia, gestión de batería LiPo y divisor ADC |
| **[Pinout](Hardware-Pinout)** | Asignación de pines del XIAO ESP32-S3, conectores y direcciones I²C |
| **[Design Files](Hardware-Design-Files)** | Esquemático, capas Gerber, reporte DRC y stackup |
| **[Complete BOM](Hardware-BOM)** | Lista completa de materiales (Altium + proveedores locales/en línea) |

---

## Recorrido de la Placa (Board Tour)

![SwimCore PCB Top](https://raw.githubusercontent.com/victoriavbon/SwimCore/main/Images/pcb_top.jpeg)
*Figura 1. Vista superior de la PCB SwimCore Rev 1.0 (46 × 29 mm) sin ensamblar.*
### Vista Frontal (Top — Componentes SMD, OLED y Sensor)
![SwimCore PCB Final Top](https://raw.githubusercontent.com/victoriavbon/SwimCore/main/Images/pcb_assembled_top.jpeg)
*Figura 2. Vista superior de la PCB SwimCore Rev 1.0 (46 × 29 mm) ensamblada.*

### Vista Trasera (Bottom — XIAO ESP32-S3 y Alimentación)
![SwimCore PCB Final Bottom](https://raw.githubusercontent.com/victoriavbon/SwimCore/main/Images/pcb_assembled_bottom.jpeg)
*Figura 3. Vista inferior de la PCB SwimCore Rev 1.0 ensamblada.*

### Conectores y Puntos de Prueba

| Ref. | Función | Detalles |
| :---: | :--- | :--- |
| **MD1** | Socket / huella XIAO ESP32-S3 | Microcontrolador principal (2×7 pines) |
| **MT2** | Sensor IMU `ICM-42670-P` | Encapsulado LGA-14 SMD |
| **U5** | Conector Pantalla OLED 0.96" | Header de 4 pines I²C (`GND`, `VCC_IN`, `SCL`, `SDA`) |
| **J_BAT** | Entrada positiva de batería | Conector de 2 pines (`284391-2`) desde `OUT+` del TP4056 |
| **J_BAT_GND** | Entrada negativa de batería | Conector de 2 pines (`284391-2`) desde `OUT-` del TP4056 a `GND` |
| **J_SW** | Interruptor maestro de encendido | Switch micro slide TH (corte físico en serie de `VBAT`) |
| **J_MOTOR** | Salida al motor vibrador | Conector de 2 pines para motor tipo moneda de 8 mm (3 V) |
| **TESTP** | Puntos de prueba de energía | Header de 2 pines (`VBAT` y `GND`) para medición con multímetro |

---

## Componentes Clave

| Categoría | Componente / MPN | Función | Ref. |
| :--- | :--- | :--- | :---: |
| **MCU** | Seeed Studio **XIAO ESP32-S3** | Procesamiento, cronómetro, I²C, ADC y control háptico | `MD1` |
| **IMU** | TDK InvenSense **ICM-42670-P** | Acelerómetro + giroscopio 6 ejes para detección de virajes | `MT2` |
| **Display** | **HS96L03W2C03** (`DM-OLED096-636`) | Pantalla OLED 0.96" $128\times64$ I²C | `U5` |
| **Driver** | **MMBT2222A** (`MMBT2222AWT3G`) | Transistor NPN SMD para conmutación del motor | `Q2` |
| **Diodos** | **1N4148WS-7-F** (`1N4148W-7-F`) | Caída de tensión en serie (`D4`) y protección *flyback* (`D5`) | `D4`, `D5` |
| **Cargador** | Módulo **TP4056 USB-C** (`ARD-CAR/TP4056`) | Carga y protección de celda LiPo 3.7 V | Externo |
| **Batería** | LiPo **3.7 V · 130 mAh** (0.48 Wh) | Fuente de energía autónoma | Externa |
| **Actuador** | Motor vibrador 8 mm plano (`MOTOR-VIB8`) | Retroalimentación háptica de vueltas y metas | Externo |

---

## Carcasa Hermética (IP67)

> **Estado: En desarrollo.**  
> El diseño mecánico de la carcasa a prueba de agua (dimensiones externas, sellado de ventana para la OLED, acceso al interruptor `J_SW` y sujeción a muñeca) se documentará en esta sección una vez concluida la validación del ensamble SMD.