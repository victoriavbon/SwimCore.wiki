# Hardware · Complete BOM

Lista consolidada de materiales para **SwimCore Rev 1.0**, integrando los designadores del esquemático de Altium con los números de parte y proveedores reales utilizados para el ensamble.

| Designadores | Cant. | Valor / Componente | Encapsulado | MPN / Referencia | Proveedor |
| :--- | :---: | :--- | :---: | :--- | :--- |
| `MD1` | 1 | Microcontrolador XIAO ESP32-S3 | Módulo 2×7 | `XIAO ESP32-S3` | Seeed Studio |
| `MT2` | 1 | IMU 6 ejes (Acelerómetro + Giroscopio) | LGA-14 | `ICM-42670-P` (`C5129967`) | LCSC Electronics |
| `U5` | 1 | Pantalla OLED 0.96" I²C $128\times64$ | Módulo 4 pines | `HS96L03W2C03` (`C5248080`) | LCSC Electronics |
| `Q2` | 1 | Transistor NPN 40 V 600 mA | SOT-23 / SC-70 | `MMBT2222A` (`MMBT2222AWT3G`) | aelectronics |
| `D4`, `D5` | 2 | Diodo de conmutación rápida 100 V | SOD-123 / SMA | `1N4148WS-7-F` (`1N4148W-7-F`) | aelectronics |
| `C13`, `C19`, `C21` | 3 | Capacitor cerámico $10\text{ }\mu\text{F}$ 50 V | SMD 1206 | `CL31B106KBHNNNE` | UNIT Electronics |
| `C14`, `C17` | 2 | Capacitor cerámico $1\text{ }\mu\text{F}$ 50 V | SMD 1206 | Genérico 1206 1uF 50V | aelectronics |
| `C15`, `C16`, `C18`, `C20`, `C24` | 5 | Capacitor cerámico $100\text{ nF}$ 25 V | SMD 1206 | Genérico 1206 100nF 25V | aelectronics |
| `R10` | 1 | Resistencia $10\text{ k}\Omega$ 1/4 W | SMD 1206 | `RTT061002FTP` | UNIT Electronics |
| `R11`, `R14` | 2 | Resistencia $4.7\text{ k}\Omega$ 1/4 W | SMD 1206 | Genérico 1206 4.7K | aelectronics |
| `R12` | 1 | Resistencia $220\text{ }\Omega$ 1/4 W | SMD 1206 | Genérico 1206 220R | aelectronics |
| `R15`, `R16` | 2 | Resistencia $100\text{ k}\Omega$ 1/4 W | SMD 1206 | Genérico 1206 100K | aelectronics |
| `J_SW` | 1 | Interruptor deslizable (provisional) | TH 3 pines | Switch micro slide TH | aelectronics |
| `J_BAT`, `J_BAT_GND`, `J_MOTOR`, `TESTP` | 4 | Headers / terminales de 2 pines | TH 2.54 mm | `284391-2` (o pin headers) | Local / TE Connectivity |
| *Externo* | 1 | Cargador LiPo USB-C | Módulo | `ARD-CAR/TP4056` | Inteligencia Artificial - Robótica |
| *Externo* | 1 | Batería LiPo 3.7 V · 130 mAh (0.48 Wh) | Celda | `LIPO-3.7/130MA` | Inteligencia Artificial - Robótica |
| *Externo* | 1 | Motor vibrador 8 mm tipo moneda plano | 3 V | `MOTOR-VIB8` | Inteligencia Artificial - Robótica |