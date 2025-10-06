# 📊 Resultados y Validación

## 🖥️ Simulación en CODESYS

Pudimos confirmar el funcionamiento acorde de la simulación en CODESYS y la incorporación correcta con los elementos y la interacción humana a partir del HMI. De este modo pudimos hacer pruebas tempranas en pro de ubicar fallas en nuestra lógica y corregirlas antes de involucrar componentes físicos.

## ⚡ Validación en OpenPLC

Gracias a las extensivas pruebas, la migración de lógica por tiempos en CODESYS a lógica por sensores en OpenPLC fue fácil y sin demora; no encontramos errores durante la migración dado que ya habían sido corregidos en la simulación previa a OpenPLC.

Al montar el prototipo físico, ignorando los errores técnicos por fallas de contacto y cableado general a las entradas del microcontrolador, registramos el funcionamiento correcto del sistema durante la fase final de pruebas del prototipo, funcionando como esperado ante los 3 tipos de cajas que puede separar el sistema.

## 🎥 Evidencia en Video

Se adjunta a la entrega un archivo de video donde se explica y muestra la lógica ladder y el HMI en CODESYS, la lógica por sensores en OpenPLC, y el funcionamiento del prototipo grabado.