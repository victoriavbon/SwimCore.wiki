# Hardware · Block Diagram

SwimCore se divide en cuatro bloques funcionales interconectados alrededor del **XIAO ESP32-S3 (`MD1`)**: alimentación/monitoreo, bus de sensores y pantalla (I²C), interrupción inercial y etapa de potencia háptica.

```mermaid
graph TD
    subgraph Alimentacion [Bloque de Alimentación]
        LIPO[Batería LiPo 3.7V 130mAh] --> TP[Cargador TP4056 USB-C]
        TP --> JBAT[J_BAT / J_BAT_GND]
        JBAT --> JSW[Switch J_SW]
        JSW -->|VBAT| C13[C13/C21 10uF]
        JSW -->|VBAT| DIV[R15/R16 100k + C24 100nF]
    end

    subgraph Control [Microcontrolador]
        MD1[XIAO ESP32-S3]
    end

    subgraph I2C_Bus [Bus I2C - 3.3V con Pull-ups 4.7k]
        RPU[R11/R14 4.7k a 3V3]
        MT2[IMU ICM-42670-P]
        U5[OLED 0.96 I2C]
    end

    subgraph Haptico [Etapa de Vibración]
        D4[Diodo D4 1N4148W]
        CMOT[C19 10uF + C20 100nF]
        D5[Diodo Flyback D5 1N4148W]
        Q2[Transistor NPN MMBT2222A]
        MOT[Motor 3V J_MOTOR]
    end

    C13 -->|VUSB Pin 14| MD1
    DIV -->|ADC_BAT Pin D1| MD1
    MD1 -->|3V3 Pin 12| RPU
    MD1 <-->|SDA D4 / SCL D5| MT2
    MD1 <-->|SDA D4 / SCL D5| U5
    MT2 -->|IMU_INT Pin D2| MD1
    MD1 -->|MOTOR_CTRL D3 via R12 220R| Q2
    JSW -->|VBAT| D4
    D4 --> CMOT
    CMOT --> MOT
    MOT --> D5
    MOT --> Q2
```

---

## Descripción de Subsistemas

1. **Bus I²C Compartido (`D4` / `D5`):** Opera a $3.3\text{ V}$ con resistencias *pull-up* externas (`R11` y `R14` de $4.7\text{ k}\Omega$). Conecta simultáneamente el sensor `ICM-42670-P` (`MT2`) y la pantalla OLED (`U5`).
2. **Línea de Interrupción (`D2`):** El pin `INT1/INT` del `ICM-42670-P` está conectado a `D2` (`IMU_INT`) para permitir detección por eventos o despertar al ESP32-S3 desde *Deep Sleep*.
3. **Etapa de Potencia Háptica (`D3`):** El XIAO controla la base del transistor NPN `Q2` (`MMBT2222A`) a través de `R12` ($220\text{ }\Omega$), con `R10` ($10\text{ k}\Omega$) como *pull-down* para evitar activaciones falsas al arrancar. El diodo `D4` en serie reduce el voltaje de la LiPo (~$3.7\text{ V} - 4.2\text{ V}$) hacia un rango seguro para el motor de $3\text{ V}$, mientras que `D5` absorbe los picos inductivos al apagar el motor.