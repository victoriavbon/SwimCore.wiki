# Hardware · Pinout

La PCB utiliza el encapsulado estándar de 14 pines de la familia Seeed Studio XIAO (`MD1`), montando un **XIAO ESP32-S3**.

---

## Asignación de Pines del XIAO ESP32-S3 (`MD1`)

| Pin Físico | Etiqueta XIAO | GPIO (ESP32-S3) | Red en Esquemático | Función |
| :---: | :---: | :---: | :--- | :--- |
| 1 | `D0` | `GPIO1` | *No conectado* | Libre |
| 2 | `D1` | `GPIO2` | **`ADC_BAT`** | Lectura analógica de voltaje de batería (divisor 1:2) |
| 3 | `D2` | `GPIO3` | **`IMU_INT`** | Interrupción `INT1` del `ICM-42670-P` (compatible con *Deep Sleep*) |
| 4 | `D3` | `GPIO4` | **`MOTOR_CTRL`** | Salida digital hacia `R12` ($220\text{ }\Omega$) y base de `Q2` |
| 5 | `D4` | `GPIO5` | **`SDA`** | Datos del bus I²C (con *pull-up* `R11` de $4.7\text{ k}\Omega$) |
| 6 | `D5` | `GPIO6` | **`SCL`** | Reloj del bus I²C (con *pull-up* `R14` de $4.7\text{ k}\Omega$) |
| 7–11 | `D6`–`D10` | `GPIO43`–`GPIO9` | *No conectados* | Libres |
| 12 | `3V3` | — | **`3V3`** | Salida regulada de $3.3\text{ V}$ para IMU y OLED |
| 13 | `GND` | — | **`GND`** | Tierra común del sistema |
| 14 | `5V` / `VUSB` | — | **`VBAT`** | Entrada de alimentación desde batería (vía `J_SW`) |

---

## Mapa del Bus I²C (`D4` / `D5`)

| Dispositivo | Ref. | Dirección I²C (7-bit) | Configuración de Dirección |
| :--- | :---: | :---: | :--- |
| **IMU `ICM-42670-P`** | `MT2` | `0x68` | Pin 1 (`AP_SDO/AP_AD0`) conectado a `GND`, Pin 12 (`AP_CS`) a `3V3` |
| **Pantalla OLED 0.96"** | `U5` | `0x3C` | Dirección estándar I²C (`SSD1306`) |

---

## Pinout de Conectores Auxiliares

| Conector | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
| :--- | :--- | :--- | :--- | :--- |
| **`U5` (OLED 0.96")** | `GND` | `VCC_IN` (`3V3`) | `SCL` | `SDA` |
| **`J_BAT`** | `OUT+` (TP4056) hacia `J_SW.1` | *Sin conexión* | — | — |
| **`J_BAT_GND`** | `GND` (`OUT-` TP4056) | *Sin conexión* | — | — |
| **`J_SW`** | Entrada desde `J_BAT.1` | Salida `VBAT` | — | — |
| **`J_MOTOR`** | Positivo del motor (Cátodo `D4` y `D5`) | Negativo del motor (Colector `Q2` y Ánodo `D5`) | — | — |
| **`TESTP`** | `VBAT` | `GND` | — | — |