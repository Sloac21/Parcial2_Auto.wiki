# 🏗️ Prototipo Funcional / Maqueta

## descripcion general
para el prototipo se uso una caja de carton donde se montaron tres sensores ubicados a diferentes alturas. cada sensor correspondia a un tamaño de caja diferente (pequeña, mediana y grande). la idea era que al detectar una caja el sistema decidiera automaticamente si debia empujarla o dejarla continuar por la cinta transportadora.  

para las cajas grandes y medianas se usaron dos selonoides conectados a los costados de la caja que al activarse empujaban la caja fuera de la banda. para las cajas pequeñas no se usaba selonoide, simplemente se dejaba que la caja siguiera hasta el final de la banda donde caia en su contenedor.  

## funcionamiento
cuando un sensor detecta una caja, manda la señal al openplc que activa el selonoide correspondiente y al mismo tiempo incrementa el contador en el display lcd i2c. los valores de conteo se muestran para las tres categorias de cajas (G, M, P).  

el sistema se alimenta con una fuente de 12v para los dos selonoides, un motor de 5v que mueve la banda transportadora y el arduino que se comunica con openplc para controlar la logica general. se usaron modulos relay single channel para manejar las cargas y un driver **L298N** para el control del motor de la banda.  

## diagrama de conexiones generales
| Componente           | Conexion / Alimentacion         | Funcion en el sistema                        |
|----------------------|----------------------------------|----------------------------------------------|
| Sensor G             | Entrada digital %IX0.1           | Detecta cajas grandes                        |
| Sensor M             | Entrada digital %IX0.2           | Detecta cajas medianas                       |
| Sensor P             | Entrada digital %IX0.3           | Detecta cajas pequeñas                       |
| Selonoide G          | Relay 1 -> 12V                   | Expulsa caja grande                          |
| Selonoide M          | Relay 2 -> 12V                   | Expulsa caja mediana                         |
| Motor banda          | L298N -> 5V                      | Mueve la cinta transportadora                |
| LCD I2C              | Pines SDA/SCL arduino            | Muestra conteo de cajas                      |
| Fuente 12V           | Linea de potencia                | Alimenta selonoides                          |
| Fuente 5V            | Linea de control                 | Alimenta motor y arduino                     |
| Arduino (OpenPLC)    | Conexion USB / Serial            | Control general del sistema                  |

## observaciones
- el comportamiento del sistema fue estable durante las pruebas, reconociendo correctamente las tres alturas.  
- los selonoides activaban con buena sincronizacion segun el tamaño de la caja.  
- el conteo en el lcd se actualizaba sin retrasos notables.  
- el sistema completo operaba con una sola alimentacion compartida entre 12v y 5v mediante reguladores.  

## resumen
el prototipo logro representar de manera fisica la automatizacion del proceso de clasificacion. se consiguio detectar las cajas, contarlas y redirigirlas segun su tamaño, integrando sensores, actuadores y controladores de forma coordinada.
