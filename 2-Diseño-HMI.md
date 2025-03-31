
![image](https://github.com/user-attachments/assets/21910fb8-ce6c-4767-bc81-ec788ac61ed5)
![image](https://github.com/user-attachments/assets/a9caf197-86ba-4271-9bbb-844773205fb0)
![image](https://github.com/user-attachments/assets/ae6bb3b8-eb18-444e-818d-e19f812d4db4)
![image](https://github.com/user-attachments/assets/9d2f7bb8-d83b-4006-910f-bad1d2bad7de)
![image](https://github.com/user-attachments/assets/3634a654-4005-4cd5-b1ac-1eeaa825ce94)
![image](https://github.com/user-attachments/assets/ff263c59-2206-4c88-9e6a-22b8a10fd135)

## 1. Propósito del HMI

El HMI (Interfaz Hombre-Máquina) fue diseñado con el objetivo de proporcionar una herramienta visual interactiva que permita al usuario **supervisar, controlar y diagnosticar en tiempo real** el funcionamiento del sistema automatizado de preparación de café. Su propósito es facilitar la **comprensión y validación** del proceso automatizado, asegurando que cada etapa sea monitoreada y ejecutada correctamente, y que cualquier fallo pueda ser identificado y corregido con rapidez.

### ¿Por qué se desarrolló en CODESYS?

El desarrollo del HMI se realizó en **CODESYS** (Control Development System) debido a las siguientes razones técnicas y funcionales:

#### 1.1. Integración nativa con el entorno PLC

CODESYS permite la creación de visualizaciones HMI directamente dentro del mismo entorno de desarrollo donde se programa el PLC en lenguaje Ladder (LD). Esto garantiza:

- Sincronización inmediata entre las variables del HMI y las variables del programa lógico.
- Eliminación de capas intermedias o protocolos adicionales (como OPC UA, Modbus, etc.).
- Reducción de errores de comunicación y mejora del tiempo de respuesta.

#### 1.2. Compatibilidad con el estándar IEC 61131-3

CODESYS es compatible con el estándar internacional **IEC 61131-3** para programación de controladores lógicos programables, permitiendo el uso de múltiples lenguajes (LD, ST, FBD, SFC). Esto lo convierte en una herramienta ideal para **entornos académicos e industriales**, donde se busca enseñar bajo estándares reales de automatización.

#### 1.3. Visualizaciones tipo SCADA embebidas

El sistema de visualización de CODESYS permite diseñar interfaces gráficas directamente en el proyecto sin necesidad de software adicional. Estas visualizaciones tipo SCADA permiten:

- Uso de botones, indicadores LED, displays digitales, gráficos de tendencia, barras de progreso, entre otros.
- Vinculación directa con variables del PLC por nombre, sin necesidad de mapeo externo.
- Simulación visual en paralelo con la ejecución lógica del PLC.
## 2. Arquitectura del HMI

El HMI desarrollado en CODESYS para este sistema de preparación automática de café sirve como interfaz de supervisión, control y diagnóstico del proceso completo. Está construido utilizando la herramienta de *Visualización* nativa del entorno CODESYS, la cual permite crear gráficos vinculados directamente a variables del PLC.

Esta interfaz está diseñada para ser usada por un operario sin conocimientos técnicos, por lo que su estructura gráfica es sencilla, con componentes bien diferenciados, indicadores visuales claros y mensajes comprensibles.

### 2.1 Componentes visuales implementados

En los videos del proyecto se identifican los siguientes elementos en la visualización:

#### 1. Botón de INICIO
- **Ubicación:** parte izquierda de la pantalla.
- **Tipo:** botón pulsador con retroalimentación visual.
- **Variable vinculada:** `INICIAR : BOOL`.
- **Función:** inicia el proceso automatizado si se detecta la presencia del vaso.

#### 2. Indicadores LED virtuales
Dispuestos en una fila horizontal cerca del centro superior de la pantalla. Cada LED se ilumina cuando el componente correspondiente está activo.

- **DISPENSADOR DE VASOS**
  - Color: verde.
  - Variable: `DISPENSADOR_VASOS`.

- **VÁLVULA DE AGUA**
  - Color: azul o verde.
  - Variable: `VALVULA_AGUA`.

- **DISPENSADOR DE CAFÉ**
  - Color: marrón o ámbar.
  - Variable: `DISPENSADOR_CAFE`.

- **AGITADOR**
  - Color: amarillo.
  - Variable: `AGITADOR`.

- **ENTREGA FINAL**
  - Color: rojo.
  - Variable: `SERVIR_CAFE`.

#### 3. Campo de texto del estado del proceso
- **Ubicación:** debajo de los LEDs.
- **Contenido:** mensajes como "Esperando vaso...", "Dispensando agua caliente", "Agitando mezcla", etc.
- **Variable vinculada:** `PASO_ACTUAL : STRING`.

#### 4. Mensaje de error en pantalla
- **Color:** rojo brillante.
- **Texto:** "ERROR: No se detecta vaso".
- **Condición:** aparece si `SENSOR_VASO = FALSE`.
- **Variable de control:** `ERROR_VASO : BOOL`.

#### 5. Contador de vasos servidos
- **Ubicación:** parte inferior derecha.
- **Tipo:** campo numérico entero.
- **Variable vinculada:** `VASOS_SERVIDOS : INT`.

#### 6. Diseño limpio y jerarquizado
- Botones y LEDs agrupados por funcionalidad.
- Mensajes importantes con alto contraste visual.
- Jerarquía gráfica clara: el flujo del proceso va de izquierda a derecha.

---

### 2.2 Flujo de interacción usuario-sistema

1. El operario presiona el botón **INICIAR** (`INICIAR := TRUE`).
2. El PLC consulta el sensor de vaso (`SENSOR_VASO`).
   - Si el vaso **no está presente**, se activa `ERROR_VASO`, aparece el mensaje de error y el sistema se bloquea.
3. Si el vaso **está presente**, el sistema:
   - Activa secuencialmente las salidas.
   - Enciende cada LED correspondiente en el HMI.
   - Actualiza `PASO_ACTUAL` con el mensaje del paso en curso.
4. Al finalizar:
   - Se incrementa `VASOS_SERVIDOS`.
   - El sistema vuelve al estado inicial, esperando nuevo ciclo.
## 3. Diseño gráfico del HMI

El diseño gráfico del HMI fue cuidadosamente estructurado para facilitar la operación por parte del usuario, ofreciendo una interfaz limpia, jerarquizada y funcional. Cada componente fue ubicado estratégicamente para representar visualmente el flujo lógico del proceso automatizado de preparación de café.

### 3.1 Estructura general de la interfaz

La pantalla de visualización está organizada de forma **horizontal y centrada**, dividiendo las funciones principales en bloques bien diferenciados:

- **Zona izquierda**: contiene el botón de inicio del proceso.
- **Zona central superior**: contiene los indicadores LED dispuestos de izquierda a derecha, representando la secuencia del proceso.
- **Zona central inferior**: muestra el mensaje de estado del proceso o de error.
- **Zona inferior derecha**: contiene el contador numérico de vasos servidos.

Esta disposición refuerza visualmente el flujo del proceso: el operario comienza en la izquierda (inicia el sistema), sigue el avance de los pasos con los LEDs y finaliza observando el estado y el conteo.

### 3.2 Organización y agrupación de elementos

- **Botón INICIAR**
  - Ubicado solo, separado del resto de elementos para evitar activaciones accidentales.
  - Color contrastante para destacarse como la acción principal.

- **Indicadores LED**
  - Alineados horizontalmente.
  - Mismo tamaño pero diferenciados por color y función.
  - Orden secuencial:
    1. Dispensador de vaso
    2. Válvula de agua
    3. Dispensador de café
    4. Agitador
    5. Motor de entrega

- **Campo de texto del estado**
  - Ubicado debajo de los LEDs.
  - Letra grande y color neutro para mensajes informativos.
  - Variable actualizada dinámicamente (`PASO_ACTUAL`).

- **Mensaje de error**
  - Se muestra en el mismo campo que el estado.
  - Texto en **rojo brillante** cuando se detecta un error (por ejemplo, falta de vaso).
  - Alta visibilidad.

- **Contador de vasos servidos**
  - Ubicado en la esquina inferior derecha.
  - Número grande y fácilmente visible.
  - Muestra el valor de la variable `VASOS_SERVIDOS`.

### 3.3 Jerarquía visual

Se sigue una jerarquía visual clara para guiar la atención del usuario:

- **Acciones importantes** como el botón INICIAR están aisladas y resaltadas.
- **Indicadores de estado** están agrupados y organizados de forma secuencial.
- **Mensajes informativos y de error** están centrados y tienen diseño legible.
- **Errores** utilizan colores agresivos (rojo) para destacarse.

### 3.4 Consideraciones estéticas y funcionales

- **Paleta de colores estándar:**
  - Verde: activo o en marcha.
  - Amarillo: en proceso.
  - Azul: líquidos (agua caliente).
  - Rojo: error o estado crítico.

- **Distribución proporcional:**
  - Se evita la saturación visual.
  - Buena separación entre secciones funcionales.

- **Retroalimentación dinámica:**
  - Cambios de color o estado visual cuando una variable cambia.
  - LED encendido/apagado refleja activación de componentes.
## 5. Relación entre el HMI y el ciclo del proceso

El HMI está directamente sincronizado con el ciclo secuencial de la lógica Ladder programada en el PLC. Cada transición del proceso tiene una representación visual específica que le permite al usuario identificar con claridad en qué etapa se encuentra la máquina y qué componentes están activos.

### Relación paso a paso

| Paso en el ciclo lógico        | Componente HMI activo                           | Descripción visual                                 |
|-------------------------------|--------------------------------------------------|----------------------------------------------------|
| Verificación de vaso          | Campo de texto `PASO_ACTUAL`: "Esperando vaso..." | Se espera una señal HIGH del sensor de vaso       |
| Dispensador de vasos activo   | LED `DISPENSADOR_VASOS` encendido               | Se ilumina el LED verde correspondiente            |
| Válvula de agua activa        | LED `VALVULA_AGUA` encendido                    | LED azul indica el paso de agua caliente           |
| Dispensador de café activo    | LED `DISPENSADOR_CAFE` encendido                | LED ámbar señala dispensación de café molido       |
| Agitador activo               | LED `AGITADOR` encendido                        | LED amarillo indica agitación en curso             |
| Motor de entrega final activo | LED `SERVIR_CAFE` encendido                     | LED rojo muestra servicio del café final           |
| Fin de proceso                | `VASOS_SERVIDOS` incrementa +1                  | El contador visible en el HMI se actualiza         |

Esta sincronización asegura que el operador pueda seguir el estado del sistema paso a paso sin necesidad de intervenir directamente ni interpretar estados internos complejos.

---

## 6. Variables utilizadas en el HMI

A continuación se presenta una tabla que resume las variables que son visibles o manipuladas desde el HMI, junto con su tipo de dato y su función en el sistema:

| Variable            | Tipo      | Rol en el sistema                        | Componente HMI vinculado               |
|---------------------|-----------|------------------------------------------|----------------------------------------|
| `INICIAR`           | `BOOL`    | Ordena iniciar el proceso                | Botón de INICIO                        |
| `SENSOR_VASO`       | `BOOL`    | Indica presencia de vaso                 | Lógica de control / validación inicial |
| `ERROR_VASO`        | `BOOL`    | Señala error por vaso ausente            | Mensaje de error en pantalla           |
| `DISPENSADOR_VASOS` | `BOOL`    | Activa el servomotor del dispensador     | LED verde                              |
| `VALVULA_AGUA`      | `BOOL`    | Activa la bomba de agua caliente         | LED azul                               |
| `DISPENSADOR_CAFE`  | `BOOL`    | Activa dispensador de café               | LED ámbar                              |
| `AGITADOR`          | `BOOL`    | Activa el motor del agitador             | LED amarillo                           |
| `SERVIR_CAFE`       | `BOOL`    | Activa motor para servir café            | LED rojo                               |
| `PASO_ACTUAL`       | `STRING`  | Describe el paso actual en ejecución     | Texto informativo                      |
| `VASOS_SERVIDOS`    | `INT`     | Contador de vasos correctamente servidos | Campo numérico                         |

Todas estas variables están conectadas directamente desde el entorno de visualización de CODESYS mediante enlaces nativos, permitiendo actualizaciones en tiempo real y control bidireccional en algunos casos.

