# *Procesador nRF51*

![nRF51](https://github.com/fgcoca/microbit/blob/master/1-Hardware/Procesador.png)

El procesador de aplicaciones nRF51 es el encargado de ejecutar los programas de usuario. Se carga una única aplicación directamente desde la memoria flash del chip que incluye el código de usuario, el código de ejecución y la pila bluetooth. Todos los pines de usuario GPIO los proporciona el procesador. El chip incluye radio a 2.4 GHz que provee capacidad Bluetooth externa al chip.

| Item | Descripción |
| ---------- | ---------- |
| Modelo   | [Nordic nRF51822-QFAA-R rev 3](https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF51822)   |
|Variante del nucleo | [ARM Cortex-M0 32 bit processor](https://www.arm.com/products/processors/cortex-m/cortex-m0.php) |
| Memoria Flash ROM | 256KB |
| Memoria RAM | 16KB |
| Velocidad | 16MHz |

# *Comunicaciones*
Formadas por el transmisor incluido en el procesador y la antena.

![](https://github.com/fgcoca/microbit/blob/master/1-Hardware/Comunicaciones.png)

* *Bluetooth*

El transmisor de 2.4GHz es compatible con las comunicaciones Bluetooth a través del Nordic S110 SoftDevice. 

| Item | Descripción |
| ---------- | ---------- |
| Stack | Bluetooth 4.1 con bluetooth de baja energia |
| Banda | 2.4GHz ISM (Industrial, Scientific and Medical) 2.4GHz..2.41GHz |
| Canales | 50 canales de 2MHz, utilizados 40 (0 a 39), 3 canales de publicidad (37,38,39) |
| Sesibilidad | En modo bluetooth de baja energia -93dBm |
| Potencia de transmisión | De -20dBM a 4dBm en pasos de 4 dB|

* *Radio de bajo nivel*

El transmisor de 2.4GHz es compatible con una serie de estándares de comunicaciones de radio, como el protocolo propietario Nordic Gazell. Este protocolo proporciona una interfaz de difusión de pequeños paquetes de radio entre otros dispositivos que admiten este protocolo.

| Item | Descripción |
| ---------- | ---------- |
| Protocolo | [Nordic Gazell](https://devzone.nordicsemi.com/documentation/nrf51/4.3.0/html/group__gzll__02__user__guide.html) |
| Banda de frecuencias | 2.4GHz |
| Velocidad del canal | 1Mbps o 2Mbps |
| Encriptación | No |
| Canales | 101 (0..100) |
| Codigos de grupo | 255 |
| Potencia de transmisión | Ocho valores de usuario configurables desde 0(-30dbm) hasta 7 (+4dbm) |
| Tamaño de carga | 32 estándar y 255 si se reconfigura |

# *Botones*
Hay dos botones en la parte frontal de micro:bit y uno en la parte posterior.

![](https://github.com/fgcoca/microbit/blob/master/1-Hardware/Botones.png)

El botón posterior de reset está conectado al interfaz KL26 y al procesador nRF51, por lo que si lo pulsamos el sistema se reinicia, tanto si está alimentado por bateria como por USB. 

Los botones frontales A y B son de propósito general para aplicaciones de usuario. Pueden trabajar con pulsaciones cortas, largas o en modo detección de pulsación A+B. Los botones están conectados mediante una resistencia de pullup a positivo de forma que con el botón sin pulsar tenemos un '1' lógico y cuando pulsamos un '0' lógico. Estos botones están conectados a los pines GPIO por lo que son accesibles externamente. 

| Item | Descripción |
| ---------- | ---------- |
| Tipo | Botones pulsadores |
| Antirrebotes | Por software para los botones A y B con periodo de 54ms |
| Pullup | Botones A y B: 4K7 externas y Reset 10K |

# *Pantalla*

![](https://github.com/fgcoca/microbit/blob/master/1-Hardware/Pantalla.png)

La pantalla es una matriz de LEDs dispuesta en 5 filas por 5 columnas que se conecta cómo una matriz de 3 filas y 9 columnas. El estado de la matriz se actualiza por software a alta velocidad para que el usuario no detecte parpadeo. Esta matriz de LEDs también se usa para detectar la luz ambiente, muestreando repetidamente el tiempo de caída de tensión en los pines de los LEDs, siendo esta proporcional a la luz ambiente. 

| Item | Descripción |
| ---------- | ---------- |
| Tipo | LED rojo SMD |
| Estructura física | Matriz de 5x5 |
| Estructura eléctrica | Matriz de 3x9 |
| Control de intensidad luminosa | 10 pasos |
| Sensor de luz ambiente | Estimación a través de algoritmo de software |
| Rango de sensibilidad | 10 niveles desde oscuro a luminosidad máxima |
| Color | centro del rojo (700nm) |

# *Sensor de movimiento*

| Item | Descripción |
| ---------- | ---------- |
| Modelo | []() |
| Modelo | []() |
| Modelo | []() |
| Modelo | []() |
| Modelo | []() |
