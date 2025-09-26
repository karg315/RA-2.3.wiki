# Actividad de Refuerzo 2.3
## Proyecto de Monitoreo de Niveles de Tanques Químicos  
**Simulación, Validación y Documentación en CODESYS y OpenPLC**

---

## Índice
- [Descripción General](#descripción-general)
- [Objetivos del Proyecto](#objetivos-del-proyecto)
- [Arquitectura de la Solución](#arquitectura-de-la-solución)
- [Task 1 – HMI en CODESYS](#task-1--hmi-en-codesys)
- [Task 2 – Validación con OpenPLC y Hardware Real](#task-2--validación-con-openplc-y-hardware-real)
- [Task 3 – Documentación en Wiki](#task-3--documentación-en-wiki)
- [Task 4 – Video Demostrativo](#task-4--video-demostrativo)
- [Materiales de Hardware](#materiales-de-hardware)
- [Conclusiones y Aprendizajes](#conclusiones-y-aprendizajes)
- [Referencias](#referencias)

---

## Descripción General
Este proyecto implementa una simulación de un sistema de control combinacional para el monitoreo de niveles de tanques de líquidos químicos.  
La solución se desarrolló en tres etapas principales:
1. **Simulación** mediante un HMI en **CODESYS**.  
2. **Validación** en hardware real usando **OpenPLC** y un **Arduino UNO**.  
3. **Documentación y demostración** a través de esta Wiki y un video final.

---

## Objetivos del Proyecto
- Diseñar un HMI interactivo que represente el estado de tres tanques químicos.  
- Implementar un control lógico que encienda indicadores de nivel (luces LED) según las señales de los sensores (señales provenientes de un DIP-Switch).  
- Validar el sistema en hardware real, garantizando que la simulación y el montaje físico funcionen de manera equivalente.  
- Proporcionar una documentación completa y un video demostrativo del proyecto.

---

## Arquitectura de la Solución
El sistema se basa en:
- CODESYS para el diseño del HMI y la lógica combinacional.  
- OpenPLC como entorno de ejecución en tiempo real.  
- Arduino UNO como controlador físico de entradas y salidas del sistema.  

**Entradas:**  
- Sensores de nivel simulados mediante un DIP-switch.  

**Salidas:**  
- Indicadores luminosos (LEDs) que representan los estados de los tanques.  

---

## Task 1 – HMI en CODESYS
### Descripción
Se diseñó un **Human-Machine Interface (HMI)** en CODESYS para simular el proceso de monitoreo.  
El HMI incluye:
- Representación gráfica de una simplificación del sistema de un tanque.  
- Indicadores visuales para cada nivel posible en el que pueden estar los líquidos químicos.  
- Botones de prueba para activar desactivar las señales de nivel.

### Pasos Realizados
1. Investigación del funcionamiento de los HMIs en entornos industriales.  
2. Creación de la interfaz en CODESYS con variables de entrada y salida.  
3. Implementación de la lógica combinacional en lenguaje Ladder para controlar los indicadores.

<p align="center">
<img width="1286" height="419" alt="Imagen 1. Diagrama Ladder implementado en CODESYS." src="https://github.com/user-attachments/assets/e5f7e030-67a9-488b-bc77-06693ce66446" />  
</p>
<p align="center">  
<em>Imagen 1. Diagrama Ladder implementado en CODESYS.</em>
</p>  

<p align="center">
  <img width="880" height="440" alt="Imagen 2. HMI implementado en CODESYS." src="https://github.com/user-attachments/assets/62a97e31-d13d-4aea-9486-80920684d7be" />
</p>
<p align="center">
  <em>Imagen 2. HMI implementado en CODESYS.</em>
</p>

---

## Task 2 – Validación con OpenPLC y Hardware Real
### Descripción
Una vez completada la simulación, se procedió a validar el sistema en hardware físico.

### Configuración
- OpenPLC ejecutándose en PC.  
- Arduino UNO configurado como dispositivo esclavo.  
- Mapeo de entradas y salidas acorde a la cantidad real de señales.

### Hardware Utilizado
| Componente | Función |
|------------|---------|
| Arduino UNO R3 | Controlador principal. |
| DIP-switch | Simulación de sensores de nivel. |
| LEDs + resistencias | Indicadores de nivel en las salidas. |
| Protoboard y jumpers | Conexiones eléctricas. |

### Procedimiento
1. Configuración del esquema en OpenPLC para generar el programa que convierte diagrama Ladder en código ejecutable en Arduino.  
2. Carga del firmware en el Arduino.  
3. Pruebas de activación y desactivación de DIP-switches verificando el encendido de los LEDs.  

<p align="center">
<img width="698" height="202" alt="Captura de pantalla 2025-09-25 225253" src="https://github.com/user-attachments/assets/b649f00c-754b-428a-b17c-96ad0b0b704a" />  
</p>
<p align="center">
  <em>Imagen 3. Esquema Ladder implementado en OpenPLC.</em>
</p>

<p align="center">
<img width="792" height="212" alt="image" src="https://github.com/user-attachments/assets/3aefb763-2464-4cd2-85cc-daecb13ddd24" />  
</p>
<p align="center">
  <em>Imagen 4. Variables implementadas en OpenPLC.</em>
</p>

<p align="center">
<img width="1920" max-width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/ec0d1d92-b62c-43b2-aca1-2e478f812da3" />  
</p>
<p align="center">
  <em>Imagen 5. Vista #1 del circuito con Arduino Uno R3.</em>
</p>

<p align="center">
<img width="1920" max-width="100%" height="auto" src="https://github.com/user-attachments/assets/4aa3c3b5-eeb9-400b-b716-6773c2e8f874" />  
</p>
<p align="center">
  <em>Imagen 6. Vista #2 del circuito con Arduino Uno R3.</em>
</p>


---

## Task 3 – Documentación en Wiki
Toda la información técnica se presenta en este repositorio de GitHub en formato **Markdown**, incluyendo:
- Explicación de la lógica combinacional.  
- Diagramas Ladder del programa en CODESYS y OpenPLC.  
- Esquemas de cableado del montaje físico.  
- Fotografías y capturas de pantalla del HMI y de las pruebas.

---

## Task 4 – Video Demostrativo
Se elaboró un video de 10 minutos mostrando:
- La simulación en CODESYS y su HMI.  
- El funcionamiento de la lógica Ladder.  
- La prueba en hardware real con OpenPLC y Arduino.  

> Enlace: [Video Explicativo](https://youtu.be/DqOBbfIZxhE)

---

## Materiales de Hardware
| Elemento | Cantidad |
|----------|----------|
| Arduino UNO R3 | 1 |
| Protoboard | 1 |
| DIP-switch de 4 posiciones | 1 |
| Resistencias 10 kΩ (pull-down) | 3 |
| LEDs (rojo/armarillo/verde) | 5 |
| Resistencias 220 Ω | 5 |
| Jumpers macho-macho | Varios |
| Cable USB | 1 |

---

## Conclusiones y Aprendizajes
- La integración de CODESYS con OpenPLC permite desarrollar y validar proyectos de automatización industrial de bajo costo.  
- La documentación en formato Wiki facilita la reproducibilidad del proyecto.  
- Se comprobó la importancia de una correcta asignación de pines y resistencias para evitar falsas lecturas.
- Verificar con calma los mensajes de error al intentar compilar el código, a veces solo es necesario descargar una librería y copiarla a la ruta en la que OpenPLC intenta compilar el código.
- Es un martirio tener el trabajo dividido en dos computadores por que cada programa tiene su forma de guardar los archivos, y rutas diferentes, por eso solo se utilizó el portátil para poder compilar el código en Arduino y el de escritorio para todo lo demás.

---

## Referencias
- [Direccionamiento Físico de OpenPLC](https://autonomylogic.com/docs/2-4-physical-addressing/)

---
