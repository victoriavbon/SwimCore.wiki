# Manuals

Documentación operativa completa de **SwimCore Rev 1.0**: Guía de Inicio Rápido, Manual de Usuario y Guía de Firmware.

---

## 1. Guía de Inicio Rápido (Quick Start Guide)

1. **Carga inicial:** Conecta un cable USB-C al módulo cargador **TP4056** hasta que el LED indicador muestre carga completa (batería LiPo al 100%, ~ $4.2\text{ V}$).
2. **Encendido:** Desliza el interruptor maestro **`J_SW`** a la posición de encendido (*ON*).
3. **Verificación de arranque:** El motor emitirá **1 pulso corto** confirmando que la pantalla OLED y el IMU respondieron correctamente en el bus I²C.
4. **Cuenta regresiva (10 s):** La pantalla mostrará `PREPARANDO NADO` con una cuenta regresiva de 10 segundos para que te acomodes en el carril. Durante este periodo el cronómetro y el contador permanecen en cero.
5. **Inicio de sesión:** Al llegar a `0s`, el motor emitirá una **vibración larga de 500 ms** y comenzará el conteo de tiempo, vueltas y distancia.

---

## 2. Manual de Usuario (User Manual)

### Interfaz en Pantalla OLED ($128 \times 64$)
* **Encabezado:** Muestra el cronómetro en formato `MM:SS.d` (minutos, segundos y décimas). Al cumplir múltiplos de 250 m, cambia temporalmente a un aviso invertido `!META 250m CUMPLIDA!`.
* **Zona central:** Muestra a la izquierda la **distancia acumulada** (en metros) y a la derecha el **número de vueltas** (25 m por vuelta).
* **Zona inferior:** Muestra el tiempo parcial de la última vuelta (`Ult: XX.Xs`) y los metros restantes para la siguiente alerta háptica (`Meta: -XXXm`).

### Código de Alertas Hápticas (Vibración)

| Evento | Patrón de Vibración | Significado |
| :--- | :--- | :--- |
| **Encendido correcto** | 1 pulso corto ($150\text{ ms}$) | Hardware (OLED + IMU) validado |
| **Inicio de nado** | 1 pulso largo ($500\text{ ms}$) | Fin de los 10 s de preparación; cronómetro activo |
| **Vuelta completada (+25 m)** | 1 pulso corto ($180\text{ ms}$) | Viraje/empuje detectado y registrado |
| **Meta parcial (cada 250 m)** | 3 pulsos largos ($400\text{ ms}$) | Bloque de 10 vueltas (250 m, 500 m, etc.) completado |
| **Error de pantalla** | 3 pulsos rápidos ($100\text{ ms}$) | Fallo de comunicación I²C con la OLED |

### Apagado y Almacenamiento
* Al terminar tu entrenamiento, desliza **`J_SW`** a la posición *OFF*. Esto corta físicamente la alimentación de toda la placa, incluyendo el divisor de batería `R15/R16`, evitando descargas profundas de la celda LiPo.

---

## 3. Guía de Firmware (Firmware Guide)

### Entorno de Desarrollo
* **IDE:** Arduino IDE 2.x
* **Paquete de placas:** `esp32` by Espressif Systems
* **Placa seleccionada:** `XIAO_ESP32S3`
* **Configuración USB:** `Tools > USB CDC On Boot > Enabled`

### Librerías Requeridas
Instala las siguientes librerías desde el Gestor de Librerías de Arduino IDE:
1. **`Adafruit SSD1306`** (y su dependencia **`Adafruit GFX Library`**) para la pantalla OLED.
2. **Librería del IMU:** `ICM42670P` (TDK InvenSense) para la PCB final con `ICM-42670-P`. *(Nota: en el prototipo de protoboard se validó inicialmente con MPU-6050 en dirección `0x68`).*

### Arquitectura del Software
El firmware está diseñado con una arquitectura **100% no bloqueante** basada en `millis()`:
* **Ahorro de energía:** Desactiva Wi-Fi (`WiFi.mode(WIFI_OFF)`) y Bluetooth (`btStop()`) al iniciar.
* **Muestreo inercial (100 Hz):** Lee acelerómetro y giroscopio cada $10\text{ ms}$ aplicando un *cooldown* mínimo entre vueltas ($12\text{ s}$ en alberca real) para evitar falsos positivos por brazadas.
* **Control háptico asíncrono:** Los patrones de vibración en `D3` se ejecutan mediante máquina de estados sin `delay()`, evitando congelar el cronómetro o perder lecturas del IMU.
* **Lectura de batería:** Lee `analogReadMilliVolts(D1) * 2` para obtener el voltaje real de la celda LiPo y mostrar alertas de batería baja.

### Procedimiento de Carga (Flashing)
1. **Apaga el interruptor `J_SW`** para desconectar la batería LiPo.
2. Conecta el **XIAO ESP32-S3** a la PC mediante un cable USB-C de datos.
3. Selecciona la placa `XIAO_ESP32S3` y el puerto COM correspondiente.
4. Haz clic en **Subir (Upload)** y espera el mensaje `Done uploading`.
5. Desconecta el cable USB-C y enciende `J_SW` para operar con batería.