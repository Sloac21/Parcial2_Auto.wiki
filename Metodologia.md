# 📐 Metodología y Diseño

La metodología aplicada en este proyecto se basó en un proceso iterativo de diseño, validación y prototipado, apoyado en el material académico y en las actividades prácticas del curso.  

## 🔍 Enfoque de Trabajo  
1. **Revisión del Enunciado:** Se analizó en detalle el documento del examen y se identificaron los requerimientos mínimos de automatización.  
2. **Especulación y Planeación:** Se realizaron discusiones dentro del equipo para proponer alternativas de solución, revisando además notas de clase y materiales complementarios.  
3. **Diseño Inicial:** Se estructuró el flujo del proceso de clasificación de cajas y se definieron los sensores, actuadores y variables necesarias.  
4. **Desarrollo en CODESYS:**  
   - Se programó la lógica en **Ladder** bajo un esquema de control por tiempo.  
   - Se diseñó un **HMI** que permite monitorear y controlar el proceso en simulación.  
5. **Implementación en OpenPLC:**  
   - Se migró la lógica de control a **OpenPLC** para su ejecución en hardware real.  
   - Se conectaron sensores y actuadores de la maqueta al PLC para validar el proceso.  
6. **Construcción del Prototipo Funcional:**  
   - Se elaboró una maqueta física con banda transportadora, sensores de tamaño y actuadores.  
   - Se realizaron pruebas para verificar la correcta clasificación de cajas.  
7. **Validación y Documentación:**  
   - Se compararon los resultados de la simulación en CODESYS con las pruebas en OpenPLC.  
   - Se documentó todo el proceso en esta Wiki, siguiendo los lineamientos del profesor.  

## 📑 Restricciones de Diseño  
- Limitación de hardware disponible (sensores y actuadores de laboratorio).  
- Tiempo restringido para la implementación.  
- Cumplimiento de normas básicas de seguridad eléctrica.  

## 📘 Estándares Aplicados  
- IEC 61131-3: Estándar internacional para lenguajes de programación de PLC.  
- Normas de seguridad en cableado y conexión de equipos eléctricos.  
- Buenas prácticas de documentación técnica en proyectos de automatización.  

