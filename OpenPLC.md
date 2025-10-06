# Validación en OpenPLC

## 🔍 Introducción a OpenPLC
En openplc se replico el mismo programa ladder desarrollado inicialmente en codesys. el objetivo era comprobar que la logica funcionara de manera equivalente en un entorno abierto y que los contadores se pudieran enlazar a variables externas para despues usarlas en otras aplicaciones. Sin embargo, ya que el enfoque del codigo cambia a comparacion de codesys (Por tiempo -> Por sensores) una parte de la logica se vio modificada, haciendo uso directo de las señales enviadas por los sensores en lugar de utilizar tiempos de demora como en el programa en codesys.

## 🛠️ Diagrama ladder
Para adaptar la logica dentro de OpenPLC se comenzo por conectar la señal de los sensores grandes y medianos directamente a los solenoides correspondientes para que al momento en que detecten a las cajas del tamaño correcto manden la señal al actuador para empujarlas de la cinta transportadora hasta sus contenedores. Ademas, el diagrama en openplc incluye tres bloques de conteo, conectados a cada sensor, para cada tipo de caja (grande, mediana y pequeña). cada bloque se activa con la señal de su sensor y con la condicion de que el sistema este en marcha (power). los contadores son de tipo **CTU** (count up), lo que significa que cada vez que se detecta una caja el valor del contador aumenta en uno.  
- el bloque **CTUG** se usa para las cajas grandes con el sensor G  
- el bloque **CTUM** se usa para las cajas medianas con el sensor M  
- el bloque **CTUP** se usa para las cajas pequeñas con el sensor P  

Tambien se incluyo una señal de reset general (ResetC) que permite reiniciar los contadores a su valor inicial cuando sea necesario. la programacion usa una variable entera inicial (InitialValue) que define desde que valor arranca el conteo.

## 🔌 Tabla de variables
las variables configuradas en openplc permiten relacionar las entradas y salidas con las direcciones internas. en la tabla se definieron las siguientes:

| #  | Name       | Class   | Type | Location  | Initial Value | Descripcion                              |
|----|-----------|---------|------|-----------|---------------|------------------------------------------|
| 1  | CTUG      | Local   | CTU  | -         | -             | contador cajas grandes                   |
| 2  | CTUM      | Local   | CTU  | -         | -             | contador cajas medianas                  |
| 3  | CTUP      | Local   | CTU  | -         | -             | contador cajas pequeñas                  |
| 4  | Start     | Local   | BOOL | %IX0.0    | -             | boton de inicio                          |
| 5  | Power     | Local   | BOOL | %QX0.0    | -             | estado del sistema                       |
| 6  | SensorG   | Local   | BOOL | %IX0.1    | -             | sensor para cajas grandes                |
| 7  | SensorM   | Local   | BOOL | %IX0.2    | -             | sensor para cajas medianas               |
| 8  | SensorP   | Local   | BOOL | %IX0.3    | -             | sensor para cajas pequeñas               |
| 9  | ResetC    | Local   | BOOL | %IX0.4    | -             | reset de contadores                      |
| 10 | SolG      | Local   | BOOL | %QX0.1    | -             | salida asociada a cajas grandes          |
| 11 | SolM      | Local   | BOOL | %QX0.2    | -             | salida asociada a cajas medianas         |
| 12 | CTG       | External| INT  | -         | -             | valor de conteo cajas grandes (externo)  |
| 13 | CTM       | External| INT  | -         | -             | valor de conteo cajas medianas (externo) |
| 14 | CTP       | External| INT  | -         | -             | valor de conteo cajas pequeñas (externo) |
| 15 | InitialValue | Local| INT  | -         | 25            | valor inicial de los contadores          |

Esta tabla asegura que cada sensor y cada actuador tenga una direccion definida y que los contadores puedan exportarse como variables externas para otras aplicaciones.

## ⚡ Codigo asociado
Openplc permite usar una extencion de arduino para escribir codigo directamente para esta plataforma. En este caso se utilizo un lcd i2c para visualizar los contadores CTG, CTM y CTP. El codigo se integra dentro del entorno de openplc y se ejecuta en cada ciclo de escaneo (500ms) escribiendo cada uno de los valores correspondientes al conteo del numero total de cada tipo de caja, obteniendo este valor desde las variables CTG, CTM y CTP. [1] 

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// LCD config (change 0x27 if your I2C address is different)
LiquidCrystal_I2C lcd(0x27, 16, 2);

// These variables come from OpenPLC (external INTs)
int CTG;
int CTM;
int CTP;

unsigned long lastUpdate = 0;
const unsigned long updateInterval = 500;

void sketch_setup()
{
  lcd.init();
  lcd.backlight();
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Bienvenido");
  delay(1000);
  lcd.clear();
}

void sketch_loop()
{
  unsigned long now = millis();

  if (now - lastUpdate >= updateInterval)
  {
    lastUpdate = now;

    lcd.clear();

    lcd.setCursor(0, 0);
    lcd.print("G:");
    lcd.print(CTG);
    lcd.print("  M:");
    lcd.print(CTM);

    lcd.setCursor(0, 1);
    lcd.print("P:");
    lcd.print(CTP);
  }
}
```
Este codigo fue desarrollado con la ayuda de la herramienta ChatGPT, el cual modifico una version preliminar de codigo de Arduino para adaptarlo a la plataforma de OpenPLC y que funcionara correctamente. Se utilizo el siguiente prompt: I have some arduino code to show 3 variables (CTG, CTM, CTP) on the LCD display. However, I noticed that the OpenPLC arduino code window has the structure of the functions as: "sketch_loop()" but my code is just "loop()". Do I need to change this? And which other changes do I need to do to make my code work properly on the arduino extension module from OpenPLC. This is the code: #include <Wire.h> #include <LiquidCrystal_I2C.h>  LiquidCrystal_I2C lcd(0x27, 16, 2); extern int CTG; extern int CTM; extern int CTP; void setup() { lcd.init(); lcd.backlight(); lcd.clear(); lcd.setCursor(0, 0); lcd.print("Bienvenido"); delay(1000); lcd.clear(); } void loop() { lcd.clear();  lcd.setCursor(0, 0); lcd.print("G:"); lcd.print(CTG); lcd.print(" M:"); lcd.print(CTM); lcd.setCursor(0, 1); lcd.print("P:"); lcd.print(CTP); delay(10); }

## 📑 Evidencias
-Ladder Openplc

<img width="1058" height="499" alt="image" src="https://github.com/user-attachments/assets/5db44499-6cef-4f59-8a16-ebbef4497bcf" />

-Tabla conexiones

<img width="601" height="452" alt="image" src="https://github.com/user-attachments/assets/d23488c1-6bc8-423b-9f61-5ebe3556e6b1" />
