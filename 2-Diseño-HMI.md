
![image](https://github.com/user-attachments/assets/aba773c7-38d1-483f-b4e9-586f21dfddce)
![image](https://github.com/user-attachments/assets/a9caf197-86ba-4271-9bbb-844773205fb0)
![image](https://github.com/user-attachments/assets/ae6bb3b8-eb18-444e-818d-e19f812d4db4)
![image](https://github.com/user-attachments/assets/9d2f7bb8-d83b-4006-910f-bad1d2bad7de)
![image](https://github.com/user-attachments/assets/3634a654-4005-4cd5-b1ac-1eeaa825ce94)
![image](https://github.com/user-attachments/assets/ff263c59-2206-4c88-9e6a-22b8a10fd135)

# 1. Propósito del HMI

El HMI (Interfaz Hombre-Máquina) fue diseñado con el objetivo de proporcionar una herramienta visual interactiva que permita al operario supervisar, controlar y monitorear en tiempo real el funcionamiento del sistema automatizado de preparación de café. Este sistema combina varios subsistemas de control secuencial, cada uno representado gráficamente en el entorno HMI para ofrecer retroalimentación inmediata al usuario.

El propósito principal del HMI es permitir una interacción intuitiva entre el operador humano y la lógica de control programada en el PLC. A través del HMI, el usuario puede activar el proceso de preparación de café, observar los tiempos asociados a cada fase y, si es necesario, cancelar el ciclo en curso. Al estar integrado con los temporizadores y condiciones lógicas del programa Ladder, el HMI refleja el estado operativo con una visualización coherente con el flujo físico del sistema.

## ¿Por qué se desarrolló en CODESYS?

El desarrollo del HMI se realizó en CODESYS (Control Development System) debido a su versatilidad, compatibilidad con estándares internacionales y su capacidad para integrar de forma nativa la visualización con la lógica de control.

### 1.1. Integración nativa con el entorno PLC

CODESYS permite diseñar interfaces HMI dentro del mismo entorno de programación del PLC. Esto garantiza:

- Sincronización directa y sin latencia entre las variables visualizadas y el estado interno del controlador lógico programable.
- Eliminación de la necesidad de protocolos externos como OPC-UA, Modbus TCP/IP u otros para enlazar lógica y visualización.
- Facilidad para pruebas, depuración y simulación conjunta de los subsistemas lógico y gráfico.

### 1.2. Compatibilidad con el estándar IEC 61131-3

CODESYS soporta los cinco lenguajes de programación definidos por el estándar IEC 61131-3, lo que lo hace apto tanto para uso académico como industrial. En este caso se utilizó el lenguaje Ladder (LD) para representar la lógica secuencial del sistema.

### 1.3. Visualizaciones tipo SCADA embebidas

La funcionalidad SCADA embebida de CODESYS permite:

- Diseñar pantallas visuales con componentes interactivos como botones, etiquetas, barras de progreso, medidores y temporizadores.
- Asignar directamente variables internas del PLC a objetos gráficos sin mapeo intermedio.
- Ejecutar simulaciones donde el comportamiento visual refleja con precisión el flujo del programa.

---

# 2. Arquitectura del HMI

El HMI de la máquina de café está estructurado como una representación visual del proceso automatizado, orientado al usuario final. La interfaz ilustra componentes clave como los dispensadores de café y agua, el mezclador central, y la entrega al vaso final. Cada componente está vinculado a una variable interna del PLC.

El diseño de esta interfaz busca simplificar el uso y aumentar la confiabilidad del sistema, eliminando ambigüedades y brindando al usuario información clara sobre el estado del proceso.

## 2.1 Componentes visuales implementados

1. **Botón de INICIO (verde)**
   - **Ubicación:** parte inferior izquierda de la interfaz.
   - **Tipo de control:** pulsador digital.
   - **Variable vinculada:** `START_MACHINE : BOOL`
   - **Función:** inicia la secuencia completa de preparación de café al activarse la lógica Ladder.

2. **Botón de CANCELAR (rojo)**
   - **Ubicación:** parte inferior derecha.
   - **Variable vinculada:** `STOP : BOOL`
   - **Función:** genera una condición de parada inmediata que desactiva todas las salidas y reinicia el sistema a estado de espera.

3. **Botón de SERVIR VASO (ON/OFF)**
   - **Ubicación funcional:** se activa dentro del ciclo cuando el usuario decide servir el contenido mezclado al vaso.
   - **Variable vinculada:** `ON_OFF : BOOL`
   - **Función:** permite realizar la acción de entrega final del café preparado.

4. **Indicadores visuales de flujo**
   - Cajas etiquetadas como "CAFÉ", "AGUA" y "MIXER" representan el flujo físico de los ingredientes y el proceso de mezcla. 
   - Se iluminan o activan según la etapa activa del proceso.

5. **Indicadores de tiempos de proceso**
   - Elementos gráficos muestran los temporizadores de cada etapa del proceso:
     - `TIEMPO CAFÉ`: tiempo durante el cual se activa la válvula de café.
     - `TIEMPO AGUA`: tiempo de dispensación de agua caliente.
     - `TIEMPO MEZCLA`: tiempo en que el mezclador permanece activo.

## 2.2 Flujo de interacción usuario-sistema

1. El operador acciona el botón `START_MACHINE`, iniciando el ciclo programado en el PLC.
2. Se activa la dispensación de café durante el tiempo especificado por la variable `ET_Cafe`.
3. Luego se acciona la salida de agua caliente controlada por el temporizador `ET_Agua`.
4. Ambos ingredientes convergen en el componente `MIXER`, activado durante el período definido por `ET_Coff`.
5. Una vez finalizado el proceso de mezcla, el operador puede presionar el botón `ON_OFF` para completar el ciclo sirviendo el café en el vaso.
6. En caso de emergencia o error, `STOP` detiene inmediatamente el proceso, apagando salidas y reiniciando el sistema.

---

# 3. Diseño gráfico del HMI

## 3.1 Estructura general de la interfaz

- **Parte superior:** visualización de los ingredientes (CAFÉ y AGUA).
- **Centro:** componente visual MIXER que actúa como elemento de integración de ingredientes.
- **Inferior:** ilustración del vaso de salida, acompañado de los botones de control.

## 3.2 Organización y agrupación de elementos

- Distribución vertical del proceso: entrada de ingredientes, procesamiento y salida.
- Separación clara entre componentes visuales y elementos de control.

## 3.3 Jerarquía visual

- Botones de acción principales están destacados mediante colores estándar (verde para iniciar, rojo para cancelar).
- Cada etapa del proceso se activa con una retroalimentación visual clara.

---

# 4. Variables utilizadas en el HMI

A continuación se presenta la tabla actualizada de variables globales utilizadas en el HMI, declaradas en el archivo `VAR_GLOBAL` del proyecto en CODESYS. Todas las variables tienen un propósito específico dentro del proceso secuencial automatizado:

| Variable Global     | Tipo  | Rol en el sistema                        | Componente HMI vinculado         |
|---------------------|-------|------------------------------------------|----------------------------------|
| `START_MACHINE`     | BOOL  | Inicia el proceso automatizado           | Botón verde de INICIO            |
| `STOP`              | BOOL  | Detiene el proceso y reinicia sistema    | Botón rojo de CANCELAR           |
| `ON_OFF`            | BOOL  | Activa la entrega final del café         | Funcionalidad de SERVIR VASO     |
| `ET_Cafe`           | TIME  | Tiempo de activación de cafetera         | Indicador de TIEMPO CAFÉ         |
| `ET_Agua`           | TIME  | Tiempo de dispensación de agua caliente  | Indicador de TIEMPO AGUA         |
| `ET_Coff`           | TIME  | Tiempo de activación del mezclador       | Indicador de TIEMPO MEZCLA       |

Todas estas variables están conectadas directamente desde el entorno de visualización de CODESYS mediante enlaces nativos, permitiendo actualizaciones en tiempo real y control bidireccional en algunos casos.

## 4.1 Relación de variables entre el PLC y las variables globales

Esta sección presenta una correspondencia entre las variables físicas del sistema de automatización (entradas/salidas reales del PLC y marcas internas) y las variables globales utilizadas en la programación con CODESYS.

En los sistemas de control automatizado, es fundamental establecer un **mapeo claro** entre el hardware físico y el entorno lógico del software. Esto permite una correcta sincronización entre lo que ocurre en el proceso físico (como abrir una válvula o activar un motor) y la lógica de control programada en el PLC.

Las variables del PLC pueden clasificarse en:
- **Entradas digitales (I):** dispositivos como botones o sensores.
- **Salidas digitales (Q):** dispositivos como válvulas, motores o LEDs.
- **Variables internas (IR):** marcas o relés internos utilizados en la lógica de control.
- **Temporizadores (TON), contadores (CTU):** herramientas de programación para eventos temporales o repetitivos.

### Tabla de relación entre hardware y software

| Variable PLC (Wiki) | Variable Global en CODESYS | Descripción técnica                                                 |
|---------------------|-----------------------------|----------------------------------------------------------------------|
| `I00_CUP`           | `CUP_OUTLET`                | Botón de detección o habilitación del vaso                          |
| `I01_START`         | `START_MACHINE`             | Pulsador de arranque para iniciar el ciclo de preparación           |
| `I02_STOP`          | `STOP`                      | Pulsador de paro de emergencia o cancelación                        |
| `I03_SENSOR`        | `SENSOR_1`                  | Sensor de nivel o presencia del vaso                                |
| `Q00_SER1`          | `WATER_FILL`                | Activación del servomotor de agua                                   |
| `Q01_SER2`          | `BEANS_FILL`                | Activación del servomotor para café molido                          |
| `Q02_LED1`          | `ON_LIGHT`                  | LED indicador de sistema en marcha                                  |
| `Q03_LED2`          | `OFF_LIGHT`                 | LED indicador de sistema detenido                                   |
| `Q04_VALVE1`        | `HOT_WATER_OUTLET`          | Salida digital para válvula de agua caliente                        |
| `Q05_VALVE2`        | `COFFEE_OUTLET`             | Salida digital para válvula de café                                 |
| `Q06_MIX`           | `SHAKER`                    | Activación del motor agitador                                       |
| `Q07_VALVE3`        | `MIX_COFFE`                 | Salida para válvula auxiliar de mezcla final                        |
| `Q08_CUPS`          | `CUP_FILL`                  | Control o conteo de vasos dispensados                               |
| `IR1`               | `POSITIVE_EDGE`             | Relé interno usado para detección de flanco ascendente              |
| `IR2`               | `COFEE_READY`               | Marca interna que indica que el café está listo                     |
| `IR3`               | `COFEE_READY_OUTLET`        | Salida lógica interna para control de entrega de café               |
| `IR4`               | `FINISH_PROCESS`            | Bandera de proceso finalizado                                       |
| `IR5`               | `ON`                        | Variable interna para mantener encendido el sistema                 |
| `IR6`               | `tag_1`                     | Variable de control auxiliar del ciclo                              |
| `TIME_CUP`          | `HOT_WATER_TIMER0`          | Temporizador relacionado con el llenado del vaso                    |
| `TON0`              | `ET_Cafe`                   | Temporizador para control del tiempo de salida de café              |
| `TON1`              | `ET_Agua`                   | Temporizador que gestiona el paso de agua caliente                  |
| `TON2`              | `ET_Coff`                   | Temporizador que controla el tiempo de mezcla                       |
| `CTU0`              | `COFFE_SERVED`              | Contador de vasos servidos acumulados durante la operación          |

> Estas variables permiten mantener una trazabilidad clara entre el diseño del sistema físico (PLC y actuadores) y la lógica desarrollada en el entorno CODESYS, alineada con buenas prácticas en sistemas embebidos y automatización industrial.


