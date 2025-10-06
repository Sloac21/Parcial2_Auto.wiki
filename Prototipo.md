![alt](url)# 🏗️ Prototipo Funcional / Maqueta

## Descripción General
El sistema completo esta ensamblado en una caja de cartón, donde se abrieron agujeros acorde a lo necesitado para alojar las piezas del sistema.

La maqueta cuenta con una cinta transportadora, potenciada por una fuente externa de poder de 5 voltios (en caso de necesitar mayor amperaje al que puede proveer el Arduino) y conectada al microcontrolador a través de un modulo L298N para alimentar al motor. Cabe destacar que el L298N estará cableado a Common Ground, lo que significa que esta conectado por la misma entrada a ambos GND de la fuente y del microcontrolador. 

A la caja de cartón se montaron tres sensores de infrarrojos ubicados a diferentes alturas. Cada sensor corresponde a un tamaño de caja diferente (pequeña de 1.3cm, mediana de 2.5cm y grande de 3.5cm). Estos sensores tienen como propósito identificar las cajas de cada tamaño y mandar una señal al Arduino. 

Acompañado a los sensores irán 2 solenoides al costado de la caja de cartón, para que en su activación empujen los objetos fuera de la cinta transportadora en distintos puntos, específicamente cuando los sensores de caja grande y mediana sean obstruídos. Cabe destacar que estos solenoides no estan conectados directamente al microcontrolador, sino que pasa primero por un relay físico [2], para evitar la avería del resto de componentes en caso de haber una subida de amperaje solicitado dentro del solenoide. Dado que los solenoides piden una corriente de 12 voltios, estarán conectados a una fuente secundaria acorde a la necesidad de voltaje. [3]

## Funcionamiento
Al activar el sistema, la banda transportadora se enciende, junto con los sensores de infrarrojos, y queda a la espera de que ingrese una caja al sistema. Cuando un sensor detecta una caja, manda la señal al Arduino, que activa el solenoide correspondiente y al mismo tiempo incrementa el contador correspondiente, que a su vez se verá en el display LCD i2c. los valores de conteo se muestran para las tres categorias de cajas ('G', 'M', 'P').

## Diagrama de conexiones generales
| Componente           | Conexión / Alimentación         | Función en el sistema                        |
|----------------------|----------------------------------|----------------------------------------------|
| Sensor G             | Entrada Digital %IX0.1           | Detecta cajas grandes.                        |
| Sensor M             | Entrada Digital %IX0.2           | Detecta cajas medianas.                       |
| Sensor P             | Entrada Digital %IX0.3           | Detecta cajas pequeñas.                       |
| Solenoide G          | Relay 1 -> 12V                   | Expulsa caja grande.                          |
| Solenoide M          | Relay 2 -> 12V                   | Expulsa caja mediana.                         |
| Motor banda          | L298N -> 5V                      | Mueve la cinta transportadora.                |
| LCD I2C              | Pines SDA/SCL Arduino            | Muestra conteo de cajas.                      |
| Fuente 12V           | Línea de Potencia                | Alimenta solenoides.                          |
| Fuente 5V            | Línea de Control                 | Alimenta motor y Arduino.                     |
| Arduino (OpenPLC)    | Conexión USB / Serial            | Control general del sistema.                  |

## Observaciones
- El comportamiento del sistema fue estable durante las pruebas, reconociendo correctamente las tres alturas.  
- Los solenoides se activaban con buena sincronización según el tamaño de la caja.  
- El conteo en el LCD se actualizaba sin retrasos notables. 
- El sistema completo opera con distintas fuentes, de 12 voltios para los solenoides y 5 voltios para el motor, junto a la conexion del arduino con el computador.  

## Diagrama de Conexiones

<img width="4400" height="667" alt="Picture1" src="https://github.com/user-attachments/assets/5622f3fb-f300-40fa-86c6-fbe5d25181c0" />

El prototipo logró representar de manera física la automatización del proceso de clasificación. Se consiguió detectar las cajas, contarlas y redirigirlas según su tamaño, integrando sensores, actuadores y controladores de forma coordinada.

Cabe destacar que en el diagrama de conexiones se reemplazaron distintos componentes por variantes similares por falta de los componentes adecuados en TinkerCad.