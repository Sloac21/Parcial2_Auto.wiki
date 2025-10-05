# 🏗️ Prototipo Funcional / Maqueta

## Descripción General
Para el prototipo se uso una caja de cartón donde se montaron tres sensores ubicados a diferentes alturas. Cada sensor correspondía a un tamaño de caja diferente (pequeña, mediana y grande). La idea era que al detectar una caja, el sistema decidiera automáticamente si debía empujarla o dejarla continuar por la cinta transportadora.  

Para las cajas grandes y medianas se usaron dos solenoides conectados a los costados de la caja que al activarse empujaban la caja fuera de la banda. Para las cajas pequeñas no se usaba selonoide, simplemente se dejaba que la caja siguiera hasta el final de la banda donde caía en su contenedor.  

## Funcionamiento
Cuando un sensor detecta una caja, manda la señal al OpenPLC, que activa el solenoide correspondiente y al mismo tiempo incrementa el contador en el display LCD i2c. los valores de conteo se muestran para las tres categorias de cajas (G, M, P).  

El sistema se alimenta con una fuente de 12 voltios para los dos solenoides, un motor de 5 voltios que mueve la banda transportadora y el arduino que se comunica con OpenPLC para controlar la lógica general. Se usaron módulos relay single channel para manejar las cargas y un driver **L298N** para el control del motor de la banda.  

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
- El sistema completo operaba con una sola alimentación compartida entre 12 voltios y 5 voltios mediante reguladores.  

## Resumen
El prototipo logró representar de manera física la automatización del proceso de clasificación. Se consiguió detectar las cajas, contarlas y redirigirlas según su tamaño, integrando sensores, actuadores y controladores de forma coordinada.