# 📦 Proyecto de Automatización – Clasificación de Cajas (Quimpaquet S.A.)

## 🎯 Objetivo del Proyecto  
### Objetivo General  
Diseñar, desarrollar e implementar un sistema automatizado de clasificación de cajas para la empresa Quimpaquet S.A., que incremente la eficiencia operativa, reduzca los errores humanos y garantice la trazabilidad del proceso logístico.  

### Objetivos Específicos  
1. Automatización del proceso: Implementar un sistema de clasificación de cajas utilizando PLC, sensores y actuadores, de manera que se reduzca la intervención manual.  
2. Interfaz Hombre-Máquina (HMI): Desarrollar en CODESYS una interfaz gráfica que permita al operador iniciar, detener y supervisar el proceso, así como identificar anomalías en tiempo real.  
3. Validación con OpenPLC: Ejecutar la lógica de control programada en Ladder sobre hardware real, empleando sensores y actuadores para validar el desempeño del sistema en condiciones físicas.  
4. Prototipo funcional: Construir una maqueta física que represente el sistema de clasificación, incluyendo el montaje eléctrico y electrónico de sensores, actuadores y PLC, para demostrar su aplicabilidad.  
5. Registro y trazabilidad: Incorporar un módulo de conteo digital que contabilice el número de cajas clasificadas por tamaño, fortaleciendo el control de inventario y la toma de decisiones gerenciales.  
6. Validación y documentación: Presentar resultados mediante pruebas de simulación y prototipo, documentar el proceso siguiendo estándares de ingeniería y dejar el sistema listo para ser escalado a nivel industrial.  

---

## 📘 Introducción y Contexto  
La empresa Quimpaquet S.A. se dedica al empaquetamiento y distribución de productos químicos industriales en el municipio de Chía y sus alrededores. En su estrategia de expansión para el trienio 2025-2027, la organización ha identificado la necesidad de optimizar sus procesos logísticos con el fin de garantizar mayor eficiencia operativa y un mejor control de inventario.  

Actualmente, el proceso de clasificación de cajas de distintos tamaños (pequeño, mediano y grande) se lleva a cabo de forma manual por los operarios en una estación de inspección. Allí, cada caja es observada visualmente y redirigida a su área de almacenamiento o despacho correspondiente.  

Este procedimiento presenta varias limitaciones críticas:  

- Alta dependencia del trabajo humano, lo que incrementa la posibilidad de errores en la clasificación.  
- Presencia de cuellos de botella en momentos de alta demanda.  
- Falta de un sistema automatizado de registro y trazabilidad de cajas procesadas.  
- Dificultad en el monitoreo en tiempo real del flujo de materiales.  

Para superar estas limitaciones, la empresa ha decidido implementar un sistema automatizado sobre su banda transportadora. Dicho sistema debe ser capaz de detectar automáticamente el tamaño de las cajas mediante sensores, clasificarlas con actuadores neumáticos o eléctricos y, finalmente, redirigirlas a su destino de almacenamiento o despacho.  

La automatización se complementará con un módulo de registro digital que contabilice las cajas clasificadas por tamaño en tiempo real, lo que permitirá mejorar la trazabilidad, la gestión de inventario y la productividad general de la compañía.  

En este proyecto se desarrollará un enfoque integral que abarca desde la simulación en CODESYS, pasando por la validación en OpenPLC, hasta la construcción de un prototipo funcional físico que permitirá comprobar la viabilidad del diseño.  

---

## Explicacion preliminar de la Solucion

La solución implementada por el grupo de trabajo, tanto para los entornos simulados como CODESYS (basado en tiempo) u OpenPLC (basado en sensores), así como para el prototipo físico, se basó en la clasificación de las cajas por tamaño en forma de “filtro en cascada”. Este enfoque se basa en utilizar tres sensores distintos en un orden específico para detectar las cajas, empezando por la más grande, siguiendo con la mediana y finalizando con la pequeña.

Esto se logra manipulando la altura de los sensores, ubicando el primero a una altura tal que solo sea capaz de detectar las cajas de tamaño grande, y así sucesivamente. Además, el funcionamiento se complementa con solenoides (actuadores), los cuales ayudan a empujar las cajas una vez detectadas hacia sus respectivos contenedores.

Este mecanismo es clave tanto para la clasificación de las cajas como para el correcto funcionamiento del sistema, ya que, según la lógica descrita anteriormente, una caja grande también sería detectada por los sensores de cajas medianas y pequeñas. Sin embargo, estos actuadores permiten retirar las cajas grandes y medianas de la cinta antes de que sean detectadas por los demás sensores de cajas más pequeñas, completando así el funcionamiento del sistema.

Cabe aclarar que solo se utilizan dos solenoides, ya que, después de filtrar las cajas grandes y medianas, únicamente quedan las cajas pequeñas sobre la cinta. Por ende, estas se dejan avanzar hasta el final para caer en su contenedor correspondiente.

---

## 📂 Contenido de la Wiki  
- [Metodología y Diseño](Metodologia)  
- [HMI en CODESYS](Codesys)  
- [Validación en OPENPLC](OpenPLC)  
- [Prototipo Funcional / Maqueta](Prototipo)  
- [Resultados y Validación](Resultados)  
- [Conclusiones](Conclusiones)  
- [Roles y Contribuciones](Roles)  
