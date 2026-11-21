# Hardware · Power

SwimCore opera de forma autónoma mediante una celda **LiPo de 3.7 V y 130 mAh (0.48 Wh)** gestionada por un módulo cargador externo **TP4056 USB-C**.

---

## Árbol de Potencia (Power Tree)

```mermaid
flowchart TD
    USB[USB-C 5V - Solo carga] --> TP4056[Módulo TP4056]
    TP4056 <--> LIPO[LiPo 3.7V 130mAh]
    TP4056 -->|OUT+ / OUT-| JSW[Switch Maestro J_SW]
    JSW -->|VBAT 3.3V - 4.2V| VUSB[XIAO Pin 14 VUSB]
    JSW -->|VBAT| D4[Diodo D4 1N4148W]
    JSW -->|VBAT| DIV[Divisor R15/R16 100k]
    VUSB -->|Regulador LDO Interno| R3V3[Carril 3V3 - Pin 12]
    R3V3 --> IMU[ICM-42670-P VDD/VDDIO]
    R3V3 --> OLED[OLED 0.96 VCC_IN]
    R3V3 --> PU[Pull-ups I2C R11/R14]
    D4 -->|~3.0V - 3.5V| MOT[Motor Vibrador J_MOTOR]
    DIV -->|0V - 2.1V| ADC[XIAO Pin D1 ADC_BAT]
```

---

## Redes de Alimentación y Desacoplo

| Red | Voltaje Nominal | Origen | Capacitores de Desacoplo | Cargas Conectadas |
| :--- | :---: | :--- | :--- | :--- |
| **`VBAT`** | $3.3\text{ V} - 4.2\text{ V}$ | LiPo vía `J_SW` | `C13` ($10\text{ }\mu\text{F}$), `C21` ($10\text{ }\mu\text{F}$) | `MD1` (`VUSB`), `D4` (rama motor), `R15` (divisor ADC), `TESTP` |
| **`3V3`** | $3.3\text{ V}$ | Regulador interno del XIAO (`Pin 12`) | `C14` ($1\text{ }\mu\text{F}$), `C16` ($100\text{ nF}$), `C17` ($1\text{ }\mu\text{F}$), `C15`/`C18` ($100\text{ nF}$) | `MT2` (`ICM-42670-P`), `U5` (OLED), `R11`, `R14` |
| **Rama Motor** | $\approx 3.0\text{ V} - 3.5\text{ V}$ | `VBAT` a través de `D4` | `C19` ($10\text{ }\mu\text{F}$), `C20` ($100\text{ nF}$) | `J_MOTOR` y diodo *flyback* `D5` |

---

## Medición de Batería (`ADC_BAT`)

Para monitorear el nivel de carga sin exceder el límite de $3.3\text{ V}$ de los pines del ESP32-S3, se implementa un divisor resistivo simétrico conectado después del interruptor `J_SW`:

* **Circuito:** `VBAT` $\rightarrow$ `R15` ($100\text{ k}\Omega$) $\rightarrow$ **`ADC_BAT`** (`D1`) $\rightarrow$ `R16` ($100\text{ k}\Omega$) $\rightarrow$ `GND`.
* **Filtrado:** Capacitor cerámico `C24` ($100\text{ nF}$) entre `ADC_BAT` y `GND` para estabilizar las lecturas del ADC.
* **Relación de voltaje:** $V_{\text{ADC}} = \frac{V_{\text{BAT}}}{2}$. Con batería al 100% ($4.2\text{ V}$), el pin `D1` recibe **$2.10\text{ V}$**. Al estar después de `J_SW`, no existe consumo parásito cuando el dispositivo está apagado.

---

## Advertencia de Seguridad Eléctrica

> **⚠️ NO conectar USB-C al XIAO y la batería LiPo al mismo tiempo.**  
> La red `VBAT` está conectada al pin 14 (`VUSB`) del XIAO ESP32-S3. Antes de conectar el cable USB-C a la computadora para programar el microcontrolador, **apaga el interruptor `J_SW`** para aislar la batería LiPo de los $5\text{ V}$ del puerto USB.

---

## Presupuesto de Corriente (Current Budget)

> *Nota: Las mediciones experimentales de corriente en reposo, nado activo y pico de vibración se registrarán en esta tabla tras el ensamble físico de la PCB Rev 1.0.*