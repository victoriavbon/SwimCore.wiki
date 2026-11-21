# FAQ · Preguntas Frecuentes y Diagnóstico

### Alimentación y Seguridad
**¿Puedo programar el XIAO ESP32-S3 por USB-C con la batería conectada?**  
No. Como `VBAT` entra por el pin 14 (`VUSB`), debes apagar el interruptor **`J_SW`** antes de conectar el cable USB-C a la computadora para evitar inyectar $5\text{ V}$ a la batería LiPo.

**¿Por qué el divisor de batería usa dos resistencias de $100\text{ k}\Omega$?**  
Para reducir el voltaje máximo de la LiPo ($4.2\text{ V}$) a $2.10\text{ V}$, protegiendo el pin `D1` del ESP32-S3 (máximo $3.3\text{ V}$). El capacitor `C24` de $100\text{ nF}$ estabiliza la lectura del ADC.

---

### Pantalla OLED y Bus I²C
**El motor vibra 3 veces rápido al encender y la pantalla no prende.**  
El XIAO no detectó la OLED en la dirección `0x3C`. Verifica que `SDA` (`D4`) y `SCL` (`D5`) no estén invertidos, que el pin `3V3` entregue $3.3\text{ V}$ y prueba cambiando la dirección en código a `0x3D`.

**La pantalla se apaga o se congela cuando se activa el motor vibrador.**  
Revisa la soldadura de los capacitores de desacoplo `C19` ($10\text{ }\mu\text{F}$) y `C20` ($100\text{ nF}$) en la rama del motor, así como `C13`/`C21` en `VBAT`. También verifica que la batería LiPo no esté descargada (< $3.5\text{ V}$).

---

### Sensor IMU y Conteo de Vueltas
**El contador marca vueltas con cualquier golpe leve en la mesa.**  
El umbral de aceleración o el tiempo de bloqueo (*cooldown*) están calibrados para pruebas rápidas de escritorio. Aumenta `UMBRAL_IMPULSO_ACCEL` (ej. a `10000`) y sube `TIEMPO_MIN_ENTRE_VUELTAS` a `12000` ms ($12\text{ s}$) para uso real en alberca.