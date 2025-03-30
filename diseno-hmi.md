## 1. Propósito del HMI

El HMI (Interfaz Hombre-Máquina) fue diseñado con el objetivo de proporcionar una herramienta visual interactiva que permita al usuario **supervisar, controlar y diagnosticar en tiempo real** el funcionamiento del sistema automatizado de preparación de café. Su propósito es facilitar la **comprensión y validación** del proceso automatizado, asegurando que cada etapa sea monitoreada y ejecutada correctamente, y que cualquier fallo pueda ser identificado y corregido con rapidez.

### 🔍 ¿Por qué se desarrolló en CODESYS?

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
