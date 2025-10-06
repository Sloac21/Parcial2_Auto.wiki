# 🖥️ Diseño e Implementación del HMI en CODESYS

## 🔍 Introducción al HMI
CODESYS (Control Development System) es una plataforma de desarrollo de software para la programación de controladores industriales (PLC), basada en el estándar internacional IEC 61131-3. CODESYS es particularmente importante en el entorno de simulación de sistemas de automatización, teniendo la capacidad de desarrollar programas en distintos lenguajes sin hardware físico, permitiendo a los usuarios probar la lógica de sus dispositivos antes de involucrar algún sistema físico. Además, permite evaluar el comportamiento del sistema y tomar decisiones a partir de estos comportamientos.
 
También permite diseñar modelos de visualización para interactuar directamente con la simulación e introducir interacciones con el sistema a partir de botones y switches, por medio de HMI (Human Machine Interface).

## ⚙️ Desarrollo en CODESYS
En el desarrollo del proyecto, usamos la herramienta de CODESYS para diseñar el sistema a partir de lenguaje ladder, reemplazando la programación basada en control por sensores (como sería el sistema en físico) por una basada en control por tiempo. Para esto usamos timers y contadores, los timers para simular la demora y la detección que harían los sensores en el sistema físico, y los contadores para el conteo de las cajas por tamaño; un contador para cajas grandes, otro para medianas y otro para pequeñas, como establece la actividad.

El diagrama Ladder se divide en ocho (8) líneas que en conjunto cumplen con todas las funciones que requiere el sistema. La primera línea presenta el inicio del sistema, donde la variable .Start estará vinculada al botón de inicio, y tendrá como función reiniciar las variables de los 3 solenoides y activar el relay .Power, que le dará conexión al resto del sistema. Del mismo modo, la segunda línea será para reiniciar la variable .Power por medio del botón Stop, deteniendo el sistema.

Las próximas tres líneas cumplirán los eventos para cada entrada de una caja al sistema. Cada línea comprobará la entrada de una caja de distinto tamaño, y por medio de timers simulará la identificación de la posición de la caja, encenderá el led asociado al tamaño de la caja, activará el respectivo solenoide para empujar la caja y activará el contador acorde para llevar cuenta de la cantidad de cajas filtradas en el sistema; contador que se encuentra en las últimas 3 líneas del sistema. Para cada una de éstas líneas habrá un temporizador inicial, que muestra la caja en una posición inicial dentro de la cinta transportadora en el HMI, que al finalizar dará paso a un segundo temporizador que representará la presencia de la caja en la primera salida: la salida de tamaño grande, lo que mostrará la caja en la salida correspondiente. Después de ésto, en la línea 4 habrá un temporizador que activará el solenoide, y en la línea 5 y 6 habrá otro temporizador que mostrará la caja en la salida mediana. De la misma forma, ahora en la línea 5 habrá un último temporizador para activar su respectivo solenoide, y en la línea 6 habrá otro timer para pasar el display de la caja al último punto de la cadena, donde saldrá a la salida de caja pequeña.

## Diseño del HMI
Para el diseño del HMI se decidió ilustrar una interfaz de control en la esquina superior izquierda del sistema, donde se ubicarán los botones de 'Start', 'Stop' y 'Reset Count', para iniciar el sistema, detener el sistema, y reiniciar los contadores respectivamente. Estos botones simularán entradas reales dentro del modelo físico, y estarán configurados en modalidad tapper, para demostrar el uso de set/reset dentro del sistema. Debajo de esta consola se ubican 3 dip-switches para simular la entrada de las cajas en el HMI, cada uno para un tamaño distinto: encender cualquiera de estas palancas activará las líneas asignadas a los procesos de detección y sorteo de cada caja, y hará uso de temporizadores para animar el viaje de la caja dentro del sistema y la activación del solenoide correspondiente.

El HMI tendrá incorporado lámparas LED para indicar distintas acciones dentro del sistema. Las lámparas verdes indicarán la detección de la caja en su respectiva salida, junto al contador visual de cuántas cajas han pasado por dicha salida; las lámparas amarillas indicarán el estado activo de los solenoides en las salidas de caja grande y mediana.

Para poder asociar de mejor manera la simulación con su equivalente real, la cinta transportadora cambiará de color a rojo en estado activo, y debajo de la cinta estarán representados los espacios donde se almacena cada tipo de caja, debajo de su respectivo solenoide o al final de la cinta.

#🔄 Diagrama Secuencial del Proceso Automatizado

El siguiente diagrama describe la secuencia de funcionamiento del sistema de clasificacion de cajas automatizado desarrollado en codesys y replicado en openplc. el control se realiza de forma secuencial por etapas temporizadas, donde cada paso activa sensores, contadores y salidas especificas segun el tamaño de la caja detectada.

---

## 📋 tabla de pasos del proceso

| Paso | Condicion / Entrada | Accion / Salida | Descripcion |
|------|----------------------|-----------------|--------------|
| **S001** | Start presionado | Power activado | inicializa el sistema y pone el plc en modo operativo |
| **S002** | Sensor detecta caja | CajaStart ON | se detecta la presencia de una caja en la banda |
| **S003** | SensorG activo | TON_SG, TON_SGSen | se identifica caja grande y se inicia temporizador de retardo |
| **S004** | TON_SGSen Q=1 | SolG ON | se activa el selonoide para expulsar la caja grande |
| **S005** | SensorM activo | TON_SM, TON_SMSen | se identifica caja mediana e inicia temporizador correspondiente |
| **S006** | TON_SMSen Q=1 | SolM ON | se activa el selonoide para la caja mediana |
| **S007** | SensorP activo | CTU_P++ | se identifica caja pequeña, se incrementa contador pero no se activa selonoide |
| **S008** | Fin de ciclo | Mostrar conteo | el valor de los contadores CTG, CTM y CTP se muestra en el lcd i2c |
| **S009** | ResetC presionado | Reset counters | todos los contadores regresan a su valor inicial |
| **S010** | Espera nueva caja | - | sistema listo para recibir la siguiente deteccion |

---

## 🔧 descripcion del flujo de operacion

1. el operador presiona start y el plc activa la variable de potencia general.  
2. cuando una caja cruza la zona de deteccion, el sensor correspondiente (G, M o P) envia la señal.  
3. dependiendo del tamaño, se ejecuta el bloque de temporizacion (TON) asociado al tipo de caja.  
4. los temporizadores controlan la activacion del selonoide que empuja la caja fuera de la banda.  
5. para las cajas pequeñas no se activa ningun selonoide; simplemente son contadas al final del recorrido.  
6. cada evento de clasificacion aumenta el contador (CTU_G, CTU_M o CTU_P).  
7. los valores son enviados a las variables externas y mostrados en pantalla lcd.  
8. el sistema se mantiene en espera hasta recibir una nueva deteccion.

---

## 🧩 representacion secuencial simplificada

[S001] Start presionado 
        ↓
[S002] Deteccion de caja
        ↓
 ┌───────────────┬───────────────┬───────────────┐
 │ Caja grande   │ Caja mediana  │ Caja pequeña  │
 │ TON_SG activo │ TON_SM activo │ CTU_P++       │
 │ SolG ON       │ SolM ON       │ Sin solenoide │
 │ CTU_G++       │ CTU_M++       │ CTU_P++       │
 └───────────────┴───────────────┴───────────────┘
        ↓
[S008] Mostrar conteo en LCD
        ↓
[S010] Esperar nueva caja


## 📑 Evidencias

### Visualización del sistema en CODESYS.
<img width="1452" height="623" alt="image" src="https://github.com/user-attachments/assets/96aa4b55-372a-44c6-9bda-6cee08105a55" />

### Variables globales definidas en CODESYS.
<img width="400" height="616" alt="image" src="https://github.com/user-attachments/assets/d795934e-31e7-48d9-894a-581861d27c80" />

### Lógica LADDER utilizada en CODESYS.
<img width="1816" height="449" alt="image" src="https://github.com/user-attachments/assets/c6110bd7-1a26-4413-b551-a4ff1028c430" />
<img width="1846" height="812" alt="image" src="https://github.com/user-attachments/assets/fe2693c0-8a48-4a94-944e-de42070e83e3" />
<img width="1815" height="413" alt="image" src="https://github.com/user-attachments/assets/7da5e923-3628-4c1c-af07-e5a7f2d7dd27" />
