# Wiki del Taller 3 - PSM2: Semáforo Peatonal - FSM - STM32

## Descripción General
Este proyecto implementa un sistema de semáforo peatonal controlado por un microcontrolador STM32, programado en C usando el entorno STM32CubeIDE. 

Utiliza una **Máquina de Estados Finitos (FSM)** para gestionar los diferentes estados del semáforo y los cambios de luces para indicar cuándo los peatones pueden cruzar.

La FSM está implementada para cambiar entre los estados **Verde**, **Verde Parpadeante** y **Rojo**, utilizando temporizadores y detectores de bordes para activar transiciones automáticas y controladas por botón.

---

### Archivo Principal
- **Core**: Contiene el código de la FSM y las librerías necesarias para su funcionamiento en el ide.


---

## Máquina de Estados Finitos (FSM)

La FSM de este proyecto está diseñada para responder tanto a cambios de tiempo como a la interacción del usuario con un botón de control. A continuación se describen los estados y transiciones.

### Estados de la FSM

| Estado                | LED Verde          | LED Rojo           | Descripción                                      | Acción                                             |
|-----------------------|--------------------|---------------------|--------------------------------------------------|----------------------------------------------------|
| **Verde**             | Encendido          | Apagado            | Indica que los peatones pueden cruzar.           | Se detiene el parpadeo en los LEDs verde y rojo.   |
| **Verde Parpadeante** | Parpadeo (5 Hz)    | Apagado            | Alerta de que el semáforo cambiará pronto.       | Temporizador configurado a 1 segundo.              |
| **Rojo**              | Apagado            | Encendido          | Indica que los peatones deben detenerse.         | Se asegura que ambos LEDs están sin parpadeo.      |

---

### Variables de Control

- **DebouncedSwitch button_switch**: Maneja el antirrebote para estabilizar la lectura del botón.
- **EdgeDetector edge_detector**: Detecta el borde de subida en el botón para ejecutar las transiciones de estado.
- **timer**: Controla la duración de cada estado.

---

### Transiciones de Estado

Las transiciones de estado dependen de dos condiciones clave:

1. **Presión del Botón** (`button_pressed`): La FSM detecta un cambio de estado si el botón registra un borde de subida. Esto asegura que el cambio solo ocurre al pulsar completamente el botón.
2. **Expiración del Temporizador** (`timer_expired`): La FSM cambia de estado cuando el temporizador del estado actual llega a su límite, avanzando al siguiente estado en la secuencia.

---

## Configuración de Hardware

- **LED Verde**: Configurado en `GPIOB, GPIO_PIN_12`.
- **LED Rojo**: Configurado en `GPIOC, GPIO_PIN_13`.
- **Botón de Control**: Configurado en `GPIOB, GPIO_PIN_5`.

---

## Ejecución

1. **Inicialización**: Se inicializan los LEDs, el botón con antirrebote, el temporizador y el detector de bordes.
2. **FSM Activa**: La máquina de estados controla las salidas de los LEDs y responde a las señales del temporizador y del botón.
3. **Secuencia de Estados**:
   - Al inicio, el sistema enciende el LED verde (`on_state_verde`).
   - Al finalizar el tiempo verde, el sistema cambia a verde parpadeante (`on_state_verde_parpadeo`), indicando que pronto pasará al rojo.
   - Finalmente, se activa el estado rojo (`on_state_rojo`), y el LED rojo se enciende.
4. **Reinicio de Ciclo**: Una vez completada la secuencia, la FSM vuelve al estado inicial y se repite el ciclo.

---

Si tiene alguna consulta no dude en comentar este repositorio o comunicarse con sus colaboradores principales.