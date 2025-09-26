# Sistema de Monitoreo de Niveles de Tanque con PLC utilizando lenguaje Ladder

Rafael Andrés Salcedo Valdivieso

## 1. Resumen 


El presente proyecto consiste en el **diseño, implementación y validación de un sistema de monitoreo de niveles de un tanque químico** utilizando **CODESYS** para la simulación de HMI y **OPENPLC** para la validación en hardware real.

El objetivo principal es demostrar cómo un sistema de automatización industrial puede:

* Supervisar el nivel de un tanque mediante sensores.
* Procesar la señal en un PLC (OPENPLC).
* Representar la información en un **HMI diseñado en CODESYS**.
* Activar alarmas o actuadores en función de los estados del tanque.

### Tecnologías utilizadas

* **CODESYS**: para el diseño del HMI y simulación del proceso.
* **OPENPLC**: para validar el sistema con hardware real.
* **Hardware físico**: ESP32 con Open-PLC, sensores simulados con DIP switch y actuadores con LEDs.

### Objetivos del trabajo

1. Diseñar una interfaz HMI en CODESYS para la supervisión del tanque.
2. Implementar la lógica de control en ladder diagram.
3. Validar el funcionamiento usando OPENPLC y hardware real.
4. Documentar el proceso de diseño, implementación y pruebas.


## 2. Diseño del Sistema

El diseño del sistema de monitoreo se realizó siguiendo una metodología lógica, partiendo de la definición de entradas y salidas, hasta llegar a la representación con compuertas lógicas, para finalmente desarrollar el diagrama Ladder.

### 1. Definición de Entradas y Salidas

* **Entradas (sensores):**

  * `S1`, `S2`, `S3` → representan el estado de los sensores de nivel en diferentes alturas del tanque.
* **Salidas (indicadores de estado):**

  * `h1`: Estado correcto.
  * `h2`: Nivel demasiado bajo.
  * `h3`: Nivel demasiado alto.
  * `h4`: Tanque vacío.
  * `h5`: Error en los sensores.


### 2. Tabla de Verdad

Se elaboró la siguiente tabla de verdad en la que se consideran todas las combinaciones de entradas (`S1`, `S2`, `S3`) y las salidas correspondientes:

| s1 | s2 | s3 | h1 (correct) | h2 (too low) | h3 (too high) | h4 (tank empty) | h5 (error) |
|----|----|----|--------------|--------------|---------------|----------------|------------|
| 1  | 1  | 1  | 0            | 0            | 0             | 1              | 0          |
| 1  | 1  | 0  | 1            | 0            | 0             | 0              | 0          |
| 1  | 0  | 1  | 0            | 0            | 0             | 0              | 1          |
| 1  | 0  | 0  | 0            | 1            | 0             | 0              | 0          |
| 0  | 1  | 1  | 0            | 0            | 1             | 0              | 0          |
| 0  | 1  | 0  | 0            | 0            | 0             | 0              | 1          |
| 0  | 0  | 1  | 0            | 0            | 0             | 0              | 1          |
| 0  | 0  | 0  | 0            | 0            | 0             | 1              | 0          |



### 3. Obtención de Ecuaciones Lógicas

A partir de la tabla de verdad se derivaron las ecuaciones para cada salida:

* **h1 (Correcto):** `h1 = S1 S2 S3'`
* **h2 (Too low):** `h2 = S1 S2' S3'`
* **h3 (Too high):** `h3 = S1 S2 S3`
* **h4 (Tank empty):** `h4 = S1' S2' S3'`
* **h5 (Error):** se simplificó usando mapa de Karnaugh:

  * `h5 = S2' S3 + S1' S2`

<img width="700" height="150" alt="image" src="https://github.com/user-attachments/assets/a6e1c1e7-b0f7-4663-8991-e5def16b6c5f" />




### 4. Implementación en Circuito Lógico

Con las ecuaciones se construyó el diagrama del circuito empleando compuertas lógicas AND, OR y NOT:

<img width="700" height="1000" alt="image" src="https://github.com/user-attachments/assets/e0d58a25-285f-4902-9877-0238caf528e0" />


Este diagrama corresponde al **diseño inicial**, antes de desarrollar el diagrama ladder e implementarlo en CODESYS y OPENPLC.


### 5. Implementación en Ladder Diagram

Una vez obtenidas las ecuaciones lógicas, se procedió a implementarlas en lenguaje **Ladder (LD)** , utilizando las operaciones básicas:

* **AND** → Representado por contactos en serie.
* **OR** → Representado por contactos en paralelo.
* **NOT** → Representado por contactos normalmente cerrados.

La siguiente figura muestra el programa en Ladder que corresponde a cada condición del sistema:

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/801d7a04-d91f-4b2a-be78-203c2afa5304" />


#### Explicación de cada renglón:

1. **Nivel Medio (`h1`)**: se activa cuando `Sensor_Bajo` y `Sensor_Medio` están encendidos y `Sensor_Alto` está apagado.
2. **Nivel Alto (`h3`)**: se activa cuando los tres sensores están encendidos simultáneamente.
3. **Nivel Bajo (`h2`)**: se activa cuando únicamente el sensor bajo está encendido.
4. **Tanque Vacío (`h4`)**: se activa cuando todos los sensores están apagados.
5. **Nivel Error (`h5`)**: se activa cuando existen combinaciones incoherentes, por ejemplo:

   * `Sensor_Alto` encendido sin que lo esté el `Sensor_Medio`.
   * `Sensor_Medio` encendido sin que lo esté el `Sensor_Bajo`.


De esta forma, el Ladder reproduce fielmente las ecuaciones obtenidas en la fase de diseño, garantizando una implementación directa en CODESYS y posteriormente en OPENPLC.



### 6. Diseño del HMI en CODESYS

Para complementar la implementación en Ladder, se diseñó una interfaz HMI (Human Machine Interface) que permite tanto **simular el comportamiento de los sensores** como **visualizar el estado del tanque**.

La interfaz está compuesta por los siguientes elementos:

* **Interruptores basculantes**: representan los tres sensores (`Sensor Bajo`, `Sensor Medio`, `Sensor Alto`). El usuario puede activarlos o desactivarlos manualmente para simular la presencia o ausencia de agua en el tanque.
* **Lámparas de señalización**: muestran las distintas alertas posibles:

  * `Alerta Vacío`
  * `Alerta Bajo`
  * `Alerta Medio`
  * `Alerta Alto`
  * `Alerta Error` (se activa ante combinaciones incoherentes de sensores).
* **Etiquetas dinámicas**: acompañan cada lámpara para reforzar visualmente la indicación del estado activo.
* **Indicador gráfico del tanque**: representado mediante tres rectángulos centrales que cambian de color según el nivel de agua detectado:

  * Vacío → los tres rectángulos permanecen apagados.
  * Bajo → se ilumina únicamente el rectángulo inferior.
  * Medio → se iluminan los dos rectángulos inferiores.
  * Alto → se iluminan los tres rectángulos.

#### Captura de la interfaz en CODESYS

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/0c7ddc9d-c011-494b-b85a-0e0624c3b994" />




Este HMI facilita la **verificación visual y en tiempo real** del correcto funcionamiento del sistema, ya que el operario puede probar distintas combinaciones de sensores y observar de inmediato la respuesta en las salidas y en la representación gráfica del tanque.

### 7. Arquitectura General del sistema


La arquitectura del sistema se compone de tres bloques principales:

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/719d5d82-5ae1-4fe6-8083-2eedcbd752b3" />


1. **Sensores de nivel (Bajo, Medio y Alto):**
   Son los encargados de detectar el estado actual del tanque. La combinación de estos tres sensores permite determinar si el tanque está vacío, en nivel bajo, medio, alto o si existe una condición de error.

2. **PLC con lógica Ladder:**
   Recibe las señales de los sensores y procesa la información utilizando la lógica de control implementada en Ladder. Según las condiciones de entrada, el PLC genera las salidas correspondientes.

3. **Interfaz Hombre-Máquina (HMI):**
   El resultado del procesamiento se muestra en la HMI de dos formas:

   * **Alarmas visuales:** Indicadores luminosos que alertan sobre el nivel del tanque (vacío, bajo, medio, alto) o posibles errores.
   * **Visualización gráfica:** Representación visual del tanque y su nivel actual para una supervisión más intuitiva.

De esta manera, el flujo de información inicia en los sensores, pasa por el procesamiento lógico en el PLC y finalmente se refleja en la HMI, que brinda retroalimentación inmediata al operador.

## Implementación
### CODESYS

Para llevar a cabo la implementación en **CODESYS**, se definieron las variables necesarias a nivel global. Estas variables representan tanto las entradas (sensores) como las salidas (indicadores de nivel y error):

```
VAR_GLOBAL
	Sensor_Bajo: BOOL;
	Sensor_Medio: BOOL;
	Sensor_Alto: BOOL;
	Nivel_Medio: BOOL;
	Nivel_Alto: BOOL;
	Nivel_Bajo: BOOL;
	Nivel_Vacio: BOOL;
	Nivel_Error: BOOL;
END_VAR
```

* **Entradas:** `Sensor_Bajo`, `Sensor_Medio`, `Sensor_Alto`
* **Salidas:** `Nivel_Vacio`, `Nivel_Bajo`, `Nivel_Medio`, `Nivel_Alto`, `Nivel_Error`

Estas variables se utilizaron tanto en la lógica Ladder como en la visualización HMI.

#### Lógica Ladder

La lógica se implementó mediante contactos en serie y paralelo para simular operaciones **AND** y **OR**. Cada red Ladder activa la salida correspondiente según la combinación de sensores, permitiendo determinar los estados de vacío, bajo, medio, alto o error.

#### HMI en CODESYS

En la interfaz HMI se integraron los siguientes elementos:

* **Interruptores basculantes:** asociados a las variables de los sensores, para simular el encendido y apagado de cada uno.
* **Lámparas de señalización:** vinculadas a las variables de los niveles y del error, mostrando el estado actual del sistema.
* **Etiquetas de alerta:** configuradas para cambiar de color (rojo en estado de alarma y gris en estado normal).
* **Representación gráfica del tanque:** un rectángulo que cambia de color a azul dependiendo del nivel de agua detectado.

#### Modo Simulación

Dado que no se conectó un PLC físico, se utilizó el **modo simulación de CODESYS**. Esto permitió ejecutar el programa, activar los sensores desde la HMI y verificar en tiempo real el funcionamiento del sistema.



### OpenPLC

#### Definición de variables  
Se declararon las variables de entrada (sensores) y salida (indicadores), asignando su dirección de memoria según la configuración de OpenPLC:  

| Nombre | Tipo | Dirección | Descripción        |
|--------|------|-----------|--------------------|
| S1     | BOOL | %IX0.0    | Sensor más bajo    |
| S2     | BOOL | %IX0.1    | Sensor medio       |
| S3     | BOOL | %IX0.2    | Sensor alto        |
| H1     | BOOL | %QX0.0    | Indicador Correcto |
| H2     | BOOL | %QX0.1    | Indicador Bajo     |
| H3     | BOOL | %QX0.2    | Indicador Alto     |
| H4     | BOOL | %QX0.3    | Indicador Vacío    |
| H5     | BOOL | %QX0.4    | Indicador Error    |

Esta asignación permitió mapear los sensores a **entradas digitales** y los indicadores a **salidas digitales**, tal como se observa en la configuración del ESP32 dentro de OpenPLC.  


#### Configuración de pines en el hardware (ESP32)  
En el apartado *I/O Config* se ajustaron los **Digital Inputs** y **Digital Outputs** para que correspondieran con las direcciones definidas en la tabla de variables:  

- **Entradas digitales:** GPIO 17, 18, 19, 21, 22, 23, 27, 32, 33  
- **Salidas digitales:** GPIO 01, 02, 03, 04, 05, 12, 13, 14, 15, 16  


#### Programación en Ladder  
Se implementó la lógica de control mediante un diagrama **Ladder**, que evalúa las condiciones de los sensores (S1, S2, S3) y activa los indicadores correspondientes (H1–H5):  

<img width="700" height="552" alt="image" src="https://github.com/user-attachments/assets/73541b46-68c1-4eaf-abac-135446c30dfb" />


- **H1 (Correcto):** activo cuando el nivel es el esperado.  
- **H2 (Bajo):** activo si el nivel no alcanza el sensor medio.  
- **H3 (Alto):** activo si se detecta sobrellenado.  
- **H4 (Vacío):** activo cuando el tanque está completamente vacío.  
- **H5 (Error):** activo cuando existe inconsistencia en la lectura de los sensores.  

El diagrama Ladder en OpenPLC mantiene la misma lógica diseñada en Codesys, pero optimizado y simplificado para la plataforma. Una vez finalizado el programa en OpenPLC Editor, se compiló y cargó directamente en el dispositivo ESP32 mediante el puerto serie.  

Posteriormente, se realizó el esquemático del circuito utilizando la herramienta WokWi. Siguiendo las direcciones puestas anteriormente en el OpenPLC.

<img width="708" height="551" alt="image" src="https://github.com/user-attachments/assets/56368450-3180-4041-882a-0bccb7130b19" />

Finalmente, se implementó el circuito real, por falta de materiales no se utilizó DIP SWITCH, en este caso se hacen cambios manuales entre 3.3V y GND.

<img width="708" height="551" alt="image" src="https://github.com/user-attachments/assets/108ab09e-7c67-44fe-9b8b-8fc2fabc7543" />


## Pruebas y Validación  

La fase de pruebas tuvo como objetivo comprobar el correcto funcionamiento de la lógica implementada, tanto en el entorno de simulación (CODESYS) como en la ejecución con hardware real (OpenPLC + ESP32).  

### 1. Pruebas en Simulación (CODESYS)  
- Se activaron los interruptores asociados a cada sensor (`Sensor_Bajo`, `Sensor_Medio`, `Sensor_Alto`) en la HMI.  
- Se observó que las lámparas y etiquetas cambiaban de estado conforme a la lógica esperada.  
- Se verificó la representación gráfica del nivel de agua (color azul) y la activación de alertas (color rojo).  

<img width="700" height="473" alt="image" src="https://github.com/user-attachments/assets/f3f54a1d-2a1d-4cfd-a0cf-c42f5b623dcd" />

Prueba Nivel Vacío.

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/a40db583-9b3b-4e87-baef-4b087c12fd10" />

Prueba Nivel Bajo.


<img width="700" height="446" alt="image" src="https://github.com/user-attachments/assets/243a8455-322c-4673-8fa8-387487d31890" />

Prueba Nivel Medio.

<img width="700" height="442" alt="image" src="https://github.com/user-attachments/assets/f751c9d7-f72b-4910-98a0-1bfdf3c9401c" />

Prueba Nivel Alto.

<img width="700" height="464" alt="image" src="https://github.com/user-attachments/assets/d01f7bf1-43a4-4219-8c46-50b54bc43a91" />

Prueba Nivel Error, para resumir se muestra una sola combinación.

**Resultado:** La lógica Ladder respondió correctamente en todos los escenarios definidos (vacío, bajo, medio, alto y error).  



### 2. Pruebas en Hardware (OpenPLC + ESP32)  
- Se cargó el programa en el ESP32 y se conectaron sensores simulados (entradas digitales) y luces piloto (salidas digitales).  
- Se evaluaron los siguientes casos:  

| Escenario | Estado Sensores (S1, S2, S3) | Salida Esperada |
|-----------|-------------------------------|-----------------|
| Vacío     | 0,0,0                         | `H4` activo |
| Bajo      | 1,0,0                         | `H2` activo |
| Medio     | 1,1,0                         | `H1` activo |
| Alto      | 1,1,1                         | `H3` activo |
| Error     | Combinaciones inconsistentes  | `H5` activo |

- Se comprobó la respuesta inmediata del sistema frente a cambios en las entradas.  
- Se validó la robustez del indicador **Error**, confirmando que detecta estados no válidos.  

**Resultado:** El sistema respondió de manera estable y confiable en todas las condiciones de prueba.  

<img width="700" height="408" alt="image" src="https://github.com/user-attachments/assets/52a74cc4-0c63-4e81-9599-95f8430ca187" />

Prueba Nivel Vacío

<img width="700" height="404" alt="image" src="https://github.com/user-attachments/assets/528356a8-3b3f-4143-adff-bd7f790b425f" />

Prueba Nivel Bajo

<img width="700" height="411" alt="image" src="https://github.com/user-attachments/assets/ad42cc77-42da-439f-a090-0fd4692a02ce" />

Prueba Nivel Medio

<img width="700" height="422" alt="image" src="https://github.com/user-attachments/assets/464b4e77-0086-474c-ba0d-5b3cf1623b9c" />

Prueba Nivel Alto

<img width="700" height="419" alt="image" src="https://github.com/user-attachments/assets/2df37129-da42-49ab-8353-8c9e73efbc37" />


Prueba Nivel Error, para resumir se muestra una sola combinación.


### 3. Conclusión de Validación  
El sistema de monitoreo de niveles de tanque cumple con los requisitos establecidos:  
- Detecta de manera confiable los niveles **vacío, bajo, medio y alto**.  
- Emite una alerta en condiciones anómalas (LED rojo de Error).  
- Funciona tanto en simulación como en ejecución real con hardware.  



## Conclusión  

La implementación del sistema de monitoreo de niveles de un tanque permitió integrar de manera exitosa el diseño lógico, la simulación en CODESYS y la validación en OpenPLC con hardware real.  

Se comprobó que el sistema es capaz de identificar con precisión los diferentes estados del tanque (**vacío, bajo, medio, alto**) y detectar condiciones anómalas mediante la señal de **error**.  

El uso de CODESYS facilitó la construcción y prueba inicial de la lógica con un HMI intuitivo, mientras que OpenPLC demostró la viabilidad del proyecto en un entorno físico utilizando el **ESP32**.  

En conjunto, el proyecto valida la importancia de los sistemas de automatización industrial para el control y supervisión de procesos, garantizando confiabilidad y escalabilidad para aplicaciones reales.  


