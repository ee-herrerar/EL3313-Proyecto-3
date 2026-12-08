# Informe técnico final — Proyecto 3: Batalla Naval sobre microprocesador RISC-V

Al contar con una estructura compleja del proyecto, se decidió explicar la respuesta de los módulos críticos, los cuales son:

- CPU RV32I (`CPU_P3_tb`)
- Interfaz GPIO del Jugador 1 (`j1_input_tb`)
- Comunicación UART (`uart_top_tb`)
- Generación de video VGA (`vga_top_dut_tb`)

## Resumen

Este proyecto implementa un sistema completo de Batalla Naval para dos jugadores sobre un SoC basado en RISC-V RV32I. El diseño integra un procesador uniciclo, memoria ROM/RAM, periféricos mapeados en memoria, UART para comunicación con una aplicación de PC, lógica VGA para la representación del tablero y un conjunto de periféricos de entrada/salida para la interacción del Jugador 1. La lógica del juego se ejecuta en firmware de ensamblador sobre el microprocesador; la aplicación en Python funciona únicamente como terminal remota del Jugador 2.

## 1. Introducción

El objetivo principal del proyecto es integrar, en una sola plataforma digital, la lógica del juego, el procesamiento de instrucciones del microprocesador y la interfaz con periféricos. El sistema final contempla dos modos de interacción:

- Jugador 1: utiliza la FPGA, observa el juego en VGA y accede al sistema con botones y switches.
- Jugador 2: interactúa desde una PC con una aplicación serial basada en Python.

La solución se apoya en la arquitectura de un SoC con buses de programa y de datos separados. La ROM contiene el firmware con la máquina de estados del juego, mientras que la RAM y los periféricos se acceden mediante memoria mapeada.

### 1.1 Marco teórico

#### 1.1.1 Arquitectura RISC-V y el conjunto base RV32I

RISC-V es una arquitectura de conjunto de instrucciones (ISA) abierta y modular. Una ISA define las instrucciones, los registros y el acceso a memoria que ve el software, pero no cómo se construye internamente el procesador. RV32I es el conjunto base de instrucciones enteras de 32 bits de RISC-V. Fue diseñado para ser suficiente como destino de un compilador y, a la vez, para reducir el hardware requerido en una implementación mínima; consta de 40 instrucciones únicas [1].

##### Modelo de programación
RV32I dispone de 32 registros de 32 bits (`x0`–`x31`) y un contador de programa (`pc`) que contiene la dirección de la instrucción actual. El registro `x0` está cableado a cero [1]. El conjunto base no define un puntero de pila ni un registro de retorno dedicados: cualquier registro puede usarse con ese fin, pero la convención de llamado estándar usa `x1` para la dirección de retorno y `x2` como puntero de pila [1]. La Tabla 1 resume los nombres de la convención (ABI) [2].

Tabla 1. Registros de RV32I según la convención de llamado.

| Registro | Alias | Función convencional |
| :--- | :--- | :--- |
| `x0` | `zero` | Constante cero |
| `x1` | `ra` | Dirección de retorno |
| `x2` | `sp` | Puntero de pila |
| `x3`, `x4` | `gp`, `tp` | Puntero global y de hilo |
| `x5`–`x7`, `x28`–`x31` | `t0`–`t6` | Temporales |
| `x8`–`x9`, `x18`–`x27` | `s0`–`s11` | Registros preservados |
| `x10`–`x17` | `a0`–`a7` | Argumentos y valores de retorno |

##### Formatos de instrucción
Todas las instrucciones miden 32 bits y se agrupan en cuatro formatos básicos (R, I, S, U), con dos variantes según el manejo del inmediato (B y J) [1]. Los registros fuente (`rs1`, `rs2`) y destino (`rd`) ocupan la misma posición en todos los formatos para simplificar la decodificación. Los inmediatos se extienden en signo, y el bit de signo está siempre en el bit 31 de la instrucción para acelerar esa extensión [1]. El campo `opcode` (bits [6:0]), junto con `funct3` y `funct7`, identifica la operación. Los formatos se muestran en la Tabla 2 y la Figura 1.

Tabla 2. Formatos de instrucción.

| Formato | Uso | Ejemplos |
| :---: | :--- | :--- |
| R | Operación entre registros | `add`, `sub`, `and`, `slt` |
| I | Inmediato, carga y salto indirecto | `addi`, `lw`, `jalr` |
| S | Almacenamiento | `sw` |
| B | Salto condicional | `beq`, `bne`, `blt`, `bge` |
| U | Inmediato superior | `lui` |
| J | Salto incondicional | `jal` |

![Figura 1. Formatos de instrucción de RV32I](../img/formatos_rv32i.png)

##### Tipos de instrucciones
- **Computacionales:** operan entre registros (formato R) o entre un registro y un inmediato de 12 bits (formato I), con operaciones aritméticas, lógicas, de comparación y de desplazamiento. `LUI` carga un inmediato de 20 bits en los bits altos de un registro y se usa para construir constantes de 32 bits [1].
- **Carga y almacenamiento:** RV32I es una arquitectura *load-store*: solo las instrucciones de carga y almacenamiento acceden a memoria, y las aritméticas operan únicamente sobre registros. El espacio de direcciones es de 32 bits y se direcciona por byte [1].
- **Transferencia de control:** saltos incondicionales (`JAL`, `JALR`), que guardan `pc+4` en el registro destino, y saltos condicionales (`BEQ`, `BNE`, `BLT`, `BGE` y sus versiones sin signo), que comparan dos registros directamente, sin usar códigos de condición [1].

El proyecto requiere un subconjunto de estas instrucciones, suficiente para ejecutar el programa del juego.

#### 1.1.2 Datapath de uniciclo y unidad de control

##### Procesador de uniciclo
En un procesador de ciclo único cada instrucción se ejecuta completa en un ciclo de reloj: se obtiene la instrucción, se decodifica, se leen los registros, se opera en la ALU, se accede a memoria si corresponde y se escribe el resultado [2]. Sus ventajas son la simplicidad y un CPI (ciclos por instrucción) igual a 1. Su desventaja es que el periodo de reloj lo fija la instrucción más lenta (típicamente `lw`), de modo que la frecuencia máxima es baja. Las alternativas son el procesador multiciclo, que reparte cada instrucción en varios ciclos, y el segmentado (*pipeline*), que traslapa varias instrucciones [2].

Los componentes principales son:

###### ALU
La unidad aritmética lógica (ALU) es la encargada de realizar operaciones aritméticas, lógicas y de desplazamiento sobre los datos. Esta recibe dos operandos y una señal de control que indica la operación que debe realizar. A partir de estos genera un resultado que puede ser utilizado por otras unidades del procesador. Además, la ALU puede generar señales de condición, como cero o menor que, las cuales permiten evaluar comparaciones entre operandos y determinar si se cumplen ciertas condiciones para realizar saltos en el programa.

###### Banco de registros
El banco de registros es una unidad de almacenamiento interna del procesador, compuesta por un conjunto de registros de tamaño fijo que permiten guardar temporalmente datos y direcciones durante la ejecución de instrucciones. Estos permiten acceder a la información de manera rápida, evitando tener que recurrir constantemente a la memoria principal. Existen diferentes tipos de registros según su función, como registros temporales, registros de guardado, punteros y registros de valor constante. El banco de registros permite realizar operaciones de lectura y escritura, donde se selecciona el registro mediante su dirección. Generalmente, dispone de varios puertos de lectura y uno o más puertos de escritura, permitiendo acceder a distintos datos simultáneamente. En cada operación de escritura se almacena un nuevo valor en el registro seleccionado, siempre que la señal de control correspondiente lo permita. Por otro lado, las operaciones de lectura permiten obtener el contenido de los registros seleccionados para utilizarlo en otras unidades del procesador. En algunas arquitecturas, como RISC-V, existe un registro constante cuyo valor siempre es cero y sobre el cual se ignoran las operaciones de escritura.

###### Generador de inmediatos
El generador de inmediatos es una unidad encargada de extraer y extender los valores inmediatos contenidos en las instrucciones. Estos valores representan datos constantes o desplazamientos que pueden utilizarse directamente durante la ejecución de una instrucción, sin necesidad de obtenerlos de un registro. Dependiendo del tipo de instrucción, los bits que contienen el valor inmediato pueden encontrarse distribuidos en diferentes posiciones. Por esta razón, el generador se encarga de reorganizarlos y extenderlos al tamaño de palabra del procesador, conservando su signo cuando corresponde.

###### Comparador de branch
El comparador de branch es una unidad encargada de evaluar las condiciones de las instrucciones de salto condicional. Para ello, compara dos valores y determina si se cumple una condición específica, como igualdad, desigualdad o una relación de orden entre ambos. El resultado de esta comparación permite determinar si se debe modificar el flujo normal de ejecución del programa o continuar con la siguiente instrucción en secuencia.

###### Contador de programa
El contador de programa (PC) es un registro encargado de almacenar la dirección de memoria de la instrucción en ejecución. Este permite mantener el seguimiento del flujo de instrucciones durante la ejecución de un programa. Normalmente, su valor se incrementa en 4 para avanzar a la siguiente instrucción. Sin embargo, cuando se presentan instrucciones de salto o bifurcación, el contador puede recibir una nueva dirección, modificando así el orden normal de ejecución. El contador de programa se actualiza de manera sincronizada con la señal de reloj, almacenando la nueva dirección en cada flanco activo.

###### Unidad de control
La unidad de control es la encargada de coordinar el funcionamiento de los diferentes componentes del procesador. Esta interpreta la instrucción actual y, a partir de ella, genera las señales de control necesarias para determinar las operaciones que debe realizar cada unidad. Entre sus funciones se encuentra controlar la lectura y escritura del banco de registros, seleccionar las operaciones de la ALU, gestionar el acceso a memoria y determinar el flujo de ejecución de las instrucciones. De esta manera, permite que los diferentes componentes trabajen de forma coordinada durante el procesamiento de las instrucciones. La Tabla 3 muestra las señales típicas [2].

Tabla 3. Señales de control típicas.

| Señal | Función |
| :--- | :--- |
| `RegWrite` | Habilita la escritura en el banco de registros |
| `MemWrite` | Habilita la escritura en memoria de datos |
| `ALUSrc` | Elige registro o inmediato como segundo operando |
| `ResultSrc` | Elige el dato a escribir: ALU, memoria o `pc+4` |
| `ImmSrc` | Indica el formato del inmediato |
| `ALUControl` | Selecciona la operación de la ALU |
| `PCSrc` | Selecciona el siguiente valor del PC |

#### 1.1.3 Entrada/salida mapeada en memoria

##### Entrada/salida mapeada en memoria (MMIO)
Un procesador accede a los datos mediante direcciones de un espacio de direcciones. En la E/S mapeada en memoria, los registros de los periféricos se asignan a direcciones de ese mismo espacio, de modo que el procesador los lee y escribe con las mismas instrucciones de carga y almacenamiento [2]. La alternativa es la E/S aislada, que usa un espacio de direcciones e instrucciones propias, como `in` y `out` en x86. RISC-V no define instrucciones de E/S separadas, por lo que MMIO es el enfoque habitual [1], [2].

##### Decodificación de direcciones
El decodificador de direcciones examina los bits más significativos de la dirección generada por el procesador y activa la señal de selección del bloque correspondiente (memoria o periférico). Además, selecciona qué dato de lectura regresa al procesador [2]. La Tabla 4 presenta el mapa definido para el proyecto.

Tabla 4. Mapa de memoria del sistema.

| Región o registro | Dirección |
| :--- | :--- |
| ROM (programa) | `0x00000000`–`0x00001FFF` |
| RAM (datos) | `0x00002000`–`0x00002FFF` |
| UART: control, TX, RX | `0x00010040`, `0x00010044`, `0x00010048` |
| Entradas del Jugador 1 | `0x00010120` |
| Displays de 7 segmentos | `0x00010130` |
| LED de estado | `0x00010138` |
| Buzzer | `0x00010140` |
| Memoria de video VGA | `0x00011000`–`0x000117FF` |

##### Registros de periféricos
Los periféricos exponen registros que suelen clasificarse como de control (escritos por el procesador), de estado (reflejan el hardware) y de datos. Cuando no se usan interrupciones, el procesador consulta periódicamente el registro de estado, técnica llamada sondeo (*polling*) [2]. Como buena práctica, se debe documentar para cada registro el significado de sus bits, los permisos de lectura y escritura y su valor de reinicio.

#### 1.1.4 Generación de video VGA

VGA (*Video Graphics Array*) es un estándar de video para monitores que usa tres señales analógicas de color (rojo, verde y azul). Un controlador VGA define la resolución mediante las señales de sincronismo horizontal (`hsync`) y vertical (`vsync`), que gobiernan el barrido de la pantalla, y debe entregar los datos de video en el instante preciso en que el haz recorre cada píxel, accediendo a la memoria de video a medida que avanza el barrido [3]. El reloj de píxel define el tiempo disponible para mostrar cada píxel [3]. Un controlador VGA es un diseño sencillo que requiere básicamente dos contadores y varios comparadores [3].

Para 640×480 a 60 Hz, la especificación indica un reloj de píxel de 25.175 MHz, aunque suele aceptarse 25 MHz como aproximación [3]. Con 25 MHz, el refresco resulta de aproximadamente 59.5 Hz (25 MHz / (800 × 525)). En este proyecto dicho reloj se obtiene mediante un PLL a partir del reloj de 100 MHz. Fuera del área visible (*front porch*, sincronismo y *back porch*) no se debe enviar color. La Tabla 5 resume los tiempos de la especificación, calculados a 25.175 MHz.

Tabla 5. Tiempos y píxeles de VGA 640×480@60 Hz.

| Intervalo | Tiempo | Píxeles o líneas |
| :--- | :--- | :--- |
| Área visible horizontal | 25.422 μs | 640 píxeles |
| Pulso de sincronismo horizontal | 3.813 μs | 96 píxeles |
| *Back porch* horizontal | 1.907 μs | 48 píxeles |
| *Front porch* horizontal | 0.636 μs | 16 píxeles |
| Línea horizontal completa | 31.777 μs | 800 píxeles |
| Área visible vertical | 15.253 ms | 480 líneas |
| Pulso de sincronismo vertical | 0.064 ms | 2 líneas |
| *Back porch* vertical | 1.048 ms | 33 líneas |
| *Front porch* vertical | 0.318 ms | 10 líneas |
| Cuadro completo | 16.683 ms | 525 líneas |

#### 1.1.5 Gráficos basados en tiles y memoria de video

Un *framebuffer* almacena el color de cada píxel. Para 640×480 con 12 bits por píxel requiere 3 686 400 bits (450 KiB), una cantidad elevada para una FPGA pequeña. La alternativa es dividir la pantalla en bloques o *tiles* y almacenar solo la información de cada bloque [4].

Con tiles de 32×32 píxeles se obtiene una cuadrícula de 20×15, es decir, 300 casillas. Con una palabra de 32 bits por casilla se usan 1200 bytes, y actualizar una casilla requiere una sola instrucción `sw`. La dirección de cada casilla es:

`dirección = VGA_BASE + (fila × 20 + columna) × 4`

Los bits [2:0] de cada palabra definen el color (agua, barco propio, impacto o fallo) y los bits restantes quedan para uso del equipo. La memoria de video es de doble puerto: el procesador escribe con el reloj del sistema y el controlador VGA lee con el reloj de píxel, por lo que se debe considerar la sincronización entre ambos dominios de reloj.

#### 1.1.6 Rebote de pulsadores y debouncing

##### Rebote de contactos
Los contactos de un pulsador mecánico no pasan de abierto a cerrado con una única transición limpia: al juntarse rebotan y generan una serie de cambios de estado antes de estabilizarse, tanto al presionar como al soltar [5]. Un rebote típico dura entre 5 y 20 ms, y la lógica digital lo interpreta como varios flancos, por lo que una sola pulsación puede registrarse varias veces [6].

##### Sincronización de la entrada
Un pulsador es una señal asíncrona respecto al reloj del sistema. Si cambia justo cuando un flip-flop la muestrea, este puede entrar en metaestabilidad. Para reducir ese riesgo, la entrada se pasa por dos flip-flops en serie, de modo que el segundo recibe un valor que ya tuvo tiempo de estabilizarse [6].

##### Debouncer por contador
Se compara la entrada sincronizada con la salida actual. Mientras difieren, un contador cuenta ciclos de reloj; si la entrada vuelve a su valor anterior, el contador se reinicia. La salida cambia solo cuando la entrada se mantiene estable durante todo el tiempo de debounce [6]. El valor máximo del contador es `f_clk × t_debounce`, y el tiempo debe ser mayor que el rebote del interruptor sin volver lenta la respuesta [5], [6]. Por ejemplo, con un reloj de 100 MHz y 10 ms se requieren 1 000 000 de ciclos (un contador de 20 bits).

##### Detección de flanco
Tras el debouncer suele agregarse un detector de flanco, que convierte cada pulsación en un único pulso de un ciclo [6]. Si el procesador lee el nivel por sondeo, el programa debe detectar el cambio para no repetir la acción mientras el botón siga presionado.

#### 1.1.7 Comunicación serial UART

##### Concepto general
UART (*Universal Asynchronous Receiver/Transmitter*) es un protocolo de comunicación de hardware entre dispositivos que transmite los datos en serie, bit por bit, sobre una sola línea por sentido. Una comunicación en ambos sentidos usa dos líneas, transmisión (Tx) y recepción (Rx), que se cruzan entre los dos dispositivos [7]. Es asíncrona porque no existe una señal de reloj compartida: el transmisor genera los bits con su propio reloj y el receptor los muestrea con el suyo [7]. En cada extremo, la UART convierte los datos paralelos del bus del dispositivo a serie para transmitir, y de serie a paralelo al recibir [7].

##### Velocidad de transmisión
Como no hay reloj común, ambos dispositivos deben configurarse con la misma velocidad de transmisión (*baud rate*), que determina la cantidad máxima de bits por segundo transferidos [7]. Si las velocidades difieren, la temporización de los bits se desajusta y se producen errores de datos. La fuente indica una diferencia tolerable de hasta aproximadamente 10 % [7], aunque en la práctica conviene mantenerla en pocos puntos porcentuales. El proyecto opera a 115200 baudios; con el formato común 8N1 cada byte ocupa 10 bits (≈ 86.8 μs).

##### Estructura de la trama
Los datos se envían en paquetes compuestos por un bit de inicio, la trama de datos, un bit de paridad opcional y uno o más bits de parada [7].

- **Bit de inicio:** en reposo la línea permanece en nivel alto. Para iniciar la transferencia, el transmisor la lleva a nivel bajo durante un periodo de bit; el receptor detecta esa transición y comienza a leer los bits de datos a la velocidad configurada [7].
- **Datos:** contienen la información transferida. Según la fuente, su longitud va de 5 a 8 bits si se usa paridad, y puede llegar a 9 sin ella; normalmente se envía primero el bit menos significativo [7].
- **Paridad:** permite al receptor detectar si algún bit cambió durante la transmisión (por interferencia, velocidades desajustadas o distancia). El receptor cuenta los bits en 1 de la trama y verifica que el total sea par (paridad par) o impar (paridad impar) según el bit recibido [7].
- **Bit(s) de parada:** el transmisor devuelve la línea a nivel alto durante uno o dos periodos de bit para indicar el fin del paquete [7].

##### Secuencia de transmisión
El proceso completo es: (1) la UART transmisora recibe el dato en paralelo desde el bus; (2) agrega los bits de inicio, paridad y parada; (3) envía el paquete en serie, y la UART receptora muestrea la línea a la velocidad configurada; (4) el receptor descarta los bits de inicio, paridad y parada; (5) convierte los datos a paralelo y los entrega a su bus [7].

##### Protocolo de trama de aplicación
La UART solo transporta bytes, por lo que sobre ella se puede definir un protocolo de trama propio. La fuente propone una estructura con encabezado (identifica al dispositivo con el que se comunica), comando, longitud de los datos, datos (carga útil), terminador y un código de verificación CRC para detectar cambios accidentales [7]. El receptor debe interpretar lo recibido según el protocolo definido, y ambos extremos deben usar una configuración idéntica [7]. En el proyecto, los bytes que no formen un mensaje válido deben descartarse sin afectar la partida.

#### 1.1.8 Reglas del juego Batalla Naval

##### Descripción general
Batalla Naval (*Battleship*) es un juego por turnos para dos jugadores. Cada jugador posee un tablero cuadriculado donde coloca en secreto su flota de barcos, y un segundo espacio donde registra los disparos que realiza sobre el tablero del oponente [8].

##### Colocación de barcos
Cada jugador ubica sus barcos ocupando casillas contiguas en orientación horizontal o vertical. Los barcos no pueden traslaparse ni salirse del tablero, y su posición permanece oculta para el oponente [8].

##### Mecánica de disparo
Por turnos, cada jugador elige una casilla del tablero rival y la declara. El oponente informa si el disparo fue un impacto (hay un barco en esa casilla) o un fallo (agua). Un barco se considera hundido cuando todas sus casillas han sido impactadas [8].

##### Condición de victoria
La partida termina cuando un jugador hunde todos los barcos del oponente, siendo este el ganador [8].

##### Variante del proyecto
Se usan tableros de 8×8 y una flota de tres barcos de 4, 3 y 2 casillas. Un disparo sobre una casilla ya atacada se ignora sin consumir turno, y tras cada disparo válido el turno pasa al otro jugador. Toda la lógica del juego se ejecuta en el procesador RISC-V; la PC funciona solo como terminal de entrada y salida.

#### 1.1.9 Biblioteca pySerial
pySerial es una biblioteca de Python para el acceso a puertos serie. El puerto se abre creando un objeto `Serial` con el nombre del puerto y, opcionalmente, parámetros como la velocidad en baudios, la paridad y el tiempo de espera (*timeout*) [9]. La escritura se realiza con `write()` y la lectura con `read()` o `readline()`; en este último caso se recomienda definir un *timeout*, pues de lo contrario puede bloquearse indefinidamente si no llega un salto de línea [9]. En un protocolo binario, una sola llamada a `read()` puede devolver una trama incompleta, por lo que la aplicación debe acumular los bytes hasta completar el mensaje.

## 2. Arquitectura general del sistema

El diseño está centrado en el top-level `soc_top`, que integra:

- `cpu`: procesador RV32I uniciclo.
- `instr_mem`: ROM de instrucciones.
- `soc_data_ram`: RAM de datos.
- `soc_interconnect`: decodificador de direcciones y multiplexor de lectura.
- `j1_input`: GPIO de entrada para botones/switches.
- `uart_top`: periférico UART para la comunicación con la PC.
- `display_7seg`: contador acumulado de victorias.
- `led_perifico`: salida de estado general.
- `buzzer_perifico`: señales sonoras de eventos.
- `vga_periph`: memoria de video y generación de video para el tablero.
- `vga_clock_gen`: reloj de 25 MHz para la salida VGA.

### 2.1 Buses del sistema

El sistema usa dos rutas principales:

- Bus de instrucciones: `ProgAddress_o` -> ROM -> `ProgInstr_i`.
- Bus de datos: direccionamiento MMIO para RAM y periféricos.

La interconexión utiliza selección por rango de dirección y multiplexación de lectura. La lógica del juego no se ejecuta en el PC; solo se interpreta en la CPU.

## 3. Microprocesador RV32I

El núcleo del proyecto es un procesador en una sola etapa (uniciclo), con soporte para las instrucciones del conjunto base RV32I requerido por el firmware del juego. El flujo sigue el esquema clásico:

1. fetch desde ROM;
2. decodificación en la unidad de control;
3. acceso a registros y memoria;
4. ejecución en la ALU;
5. escritura de resultados y control de flujo.

Los módulos relevantes son:

- `main_decoder.sv`
- `alu_decoder.sv`
- `control_unit.sv`
- `datapath.sv`
- `reg_file.sv`
- `ALU.sv`
- `Extend.sv`

La ALU cubre operaciones aritméticas, lógicas y comparaciones; el datapath y la unidad de control resuelven la toma de decisiones del flujo del programa, incluyendo saltos condicionales y de subrutina.

### 3.1 Análisis del testbench `CPU_P3_tb`

El testbench conecta la CPU a una ROM combinacional de prueba y a una memoria de datos. Codifica un programa RV32I que ejercita operaciones aritméticas y lógicas, desplazamientos, comparaciones con y sin signo, accesos `sw`/`lw`, branches, `jal` y `jalr`. Tras mantener el reset activo por dos flancos, libera la CPU y permite ejecutar el programa durante 96 ciclos; luego compara los valores esperados de 26 registros y de la palabra escrita en memoria. Cualquier diferencia incrementa el contador de errores y termina la prueba con `$fatal`.

![Diagrama de tiempo del testbench CPU_P3_tb](simulaciones_vivado/cpu_top-tb.png)

En la figura se observa el reloj de período 10 ns y la liberación del reset al inicio. Después, la dirección de programa y la instrucción avanzan por el programa de prueba; los buses de datos muestran los resultados de las operaciones y el pulso de escritura en memoria para almacenar el valor `123` en la dirección `64`. La captura llega aproximadamente hasta 800 ns, antes de que el testbench ejecute las comparaciones finales, que ocurren después de los 96 flancos de reloj. Por tanto, la forma de onda ilustra la ejecución y el acceso a memoria, mientras que la confirmación completa depende del mensaje `CPU_P3: todas las verificaciones pasaron`; si un resultado no coincide, la prueba falla explícitamente. El datapath habilita el avance y la escritura de registros en ciclos alternos, lo que permite que las instrucciones y sus resultados se estabilicen antes de actualizar el estado.

## 4. Memoria y mapeo de periféricos

La RAM y los periféricos se acceden mediante direcciones mapeadas en memoria. La tabla muestra los rangos definidos en `soc_interconnect.sv`.

| Periférico | Base | Rango de acceso |
|---|---|---|
| UART | `0x0001_0040` | `0x0001_0040` a `0x0001_004B` |
| GPIO / botones | `0x0001_0120` | `0x0001_0120` a `0x0001_0123` |
| Display 7 segmentos | `0x0001_0130` | `0x0001_0130` a `0x0001_0133` |
| LED | `0x0001_0138` | `0x0001_0138` a `0x0001_013B` |
| Buzzer | `0x0001_0140` | `0x0001_0140` a `0x0001_0143` |
| VGA | `0x0001_1000` | `0x0001_1000` a `0x0001_17FF` |

La RAM de datos se usa para el estado del juego, contadores, tableros y variables del firmware. La arquitectura hace que la aplicación del Jugador 2 sólo envíe entradas al sistema por UART; la validación final se mantiene en la CPU.

## 5. Interfaz del Jugador 1

El periférico de entrada `j1_input` sincroniza, filtra y convierte la señal física de los botones/switches en palabras de 32 bits accesibles desde el bus MMIO. Los bits funcionales del sistema son:

- bit 6: `btnC` / reset general
- bit 5: `btnU` / arriba
- bit 4: `btnD` / abajo
- bit 3: `btnL` / izquierda
- bit 2: `btnR` / derecha
- bit 1: `sw[1]` / rotar
- bit 0: `sw[0]` / confirmar

La lógica de debouncing y sincronización evita rebotes y metabilidad al conectar señales asíncronas de la placa con el dominio del reloj del sistema.

### 5.1 Análisis del testbench `j1_input_tb`

El testbench comprueba tres comportamientos de `j1_input`: que el registro leído sea cero durante el reset, que una entrada de botones recién modificada no aparezca inmediatamente en la lectura y que habilitar una escritura suprima la lectura. Después de liberar el reset, aplica `btns_in = 7'b0101010` (0x2A) y espera cuatro flancos de reloj; como ese intervalo es mucho menor que el requerido por el filtro anti-rebote, `rdata_o[6:0]` debe seguir en cero. Finalmente activa `write_enable_i` y verifica que `rdata_o` permanezca en cero.

![Diagrama de tiempo del testbench j1_input_tb](simulaciones_vivado/j1_input-tb.png)

La forma de onda muestra el reset inicialmente activo, su liberación cerca de 20 ns y el cambio de las entradas a 0x2A, mientras la salida leída continúa en cero. Esto es lo esperado: el sincronizador y el debouncer evitan que un cambio breve o reciente de los botones se refleje como una pulsación válida. Al activar `write_enable_i`, el periférico también mantiene la salida de lectura en cero, tal como define su interfaz. Las aserciones verifican estos valores y detienen la simulación con `$fatal` ante cualquier discrepancia; por ello, que el testbench termine con `j1_input_tb: PASS` confirma el comportamiento esperado para los casos probados.

## 6. Periféricos de salida

### 6.1 UART

El módulo `uart_top` representa la capa de comunicación entre la FPGA y la aplicación en PC. La terminal serial se configura en 115200 baudios, 8N1, y usa una capa de protocolo para tramas de comando y respuesta. El diseño es compatible con la estructura del programa del Jugador 2 y la lógica del juego en ensamblador.

#### Análisis del testbench `uart_top_tb`

La Figura muestra una prueba de integración breve del top UART. El reloj tiene un período de 10 ns y el testbench mantiene activo el reset al inicio; durante ese intervalo, el registro de estado leído en `addr_i = 0` vale cero. Después libera el reset y activa `write_enable_i` con `addr_i = 1` y `wdata_i = 0x5A`. Esa dirección corresponde al registro de transmisión: la escritura solicita enviar el byte `0x5A` y pone ocupado al transmisor. Al volver a `addr_i = 0`, `rdata_o` muestra `1`, que corresponde al bit `tx_busy` del registro de estado; a continuación, `tx_pin` deja el nivel alto de reposo e inicia la trama con el bit de inicio bajo.

![Forma de onda del testbench uart_top_tb](simulaciones_vivado/uart_top-tb.png)

El top tiene un funcionamiento coherente con esta prueba porque conecta el generador de ticks de sobremuestreo con los bloques de transmisión y recepción, inicia la transmisión al escribir en el offset de TX, y expone las banderas y los datos recibidos mediante los offsets de lectura definidos. El reset también inicializa el estado del periférico y mantiene `tx_pin` en reposo alto. En esta simulación se usan `SYS_CLK_FREQ = 1000`, `BAUD_RATE = 10` y `OVERSAMPLE = 4` para ajustar la temporización; no son los parámetros de operación final indicados arriba.

El alcance del testbench es de *smoke test*: comprueba que el estado después del reset es cero, que la lectura del estado no contiene valores desconocidos tras la escritura y que `tx_pin` sigue definido después de 100 ciclos. No compara los bits recibidos por el pin RX ni verifica la trama TX completa, por lo que esta forma de onda valida el reset y el inicio de la ruta de transmisión, pero no sustituye las pruebas específicas de transmisión y recepción.

### 6.2 VGA

El módulo `vga_periph` maneja la memoria de video, el render del tablero y las señales de sincronización `hsync` y `vsync`. Se integra con el reloj de 25 MHz generado por `vga_clock_gen`, y trabaja sobre una memoria de tiles por celda para mostrar el estado del tablero, impactos, barcos y mensajes del HUD.

#### Análisis del testbench `vga_top_dut_tb`

El testbench genera dos relojes (CPU de 10 ns y VGA de 40 ns), libera el reset y escribe cinco tiles en la memoria de video, desde la dirección base `0x00011000`. La figura muestra esa secuencia: las direcciones `0x11000`, `0x11004`, `0x11050`, `0x11054` y `0x114AC` corresponden a los índices 0, 1, 20, 21 y 299, con datos de color de 0 a 4. En el intervalo capturado, `hsync` y `vsync` permanecen altos y los contadores `checks` y `errors` siguen en cero; esto corresponde a la etapa de inicialización y escritura, antes de que el testbench llegue a las verificaciones de píxeles.

![Forma de onda del testbench vga_top_dut_tb](simulaciones_vivado/vga_top-tb.png)

Luego, el testbench verifica el pulso de sincronismo horizontal, los colores esperados para agua, barco, impacto, fallo y el tile final, y que la salida RGB sea negra durante el intervalo de blanking. Cada discrepancia incrementa `errors` y, si hay errores, la simulación termina con `$fatal`; por eso, un resultado final con siete verificaciones y cero errores confirma que las escrituras, el render y las señales VGA se comportan de acuerdo con lo esperado. La captura mostrada por sí sola documenta las escrituras iniciales, no el resultado de esas verificaciones posteriores.

### 6.3 Display y buzzer

El display 7 segmentos sirve como marcador de victorias por jugador. El buzzer ofrece retroalimentación sonora para eventos del juego como impacto, fallo, colocación inválida, barco hundido y victoria.

## 7. Firmware y lógica del juego

La programación del juego se desarrolla en lenguaje ensamblador y se genera con el script `modulos/ensamblador/assembly.py`. La ROM del sistema se alimenta con ese firmware; la lógica del juego incluye:

- colocación inicial de barcos,
- turnos alternados,
- validación de entradas del Jugador 1 y del Jugador 2,
- control del tablero,
- detección de impactos y hundimientos,
- manejo del estado final del partido,
- interacción con periféricos de salida.

La aplicación Python no implementa la lógica del juego; es una terminal de entrada/salida del Jugador 2. El control de reglas se mantiene dentro del microprocesador para cumplir el planteamiento del proyecto.

## 8. Protocolo de aplicación para UART

El protocolo serial se define en `pc_app/uart_protocol.py` y en la aplicación hija `battleship_uart.py`. El flujo del sistema incluye tramas de comando y eventos de estado, con delimitadores, longitud y control de errores. La comunicación se realiza con formato compacto para evitar sobrecarga del CPU y mantener un flujo determinista del juego.

## 9. Bancos de prueba y validación

El repositorio incluye una batería de tests SystemVerilog en `modulos/tb` para validar módulos clave del diseño:

- `cpu/`: ALU, datapath, decodificadores, control unit, registros, memoria de instrucciones, memoria de datos, instrucciones RV32I.
- `peripheral/gpio/`: sincronizador, debouncer y entrada de botones.
- `peripheral/uart/`: transmisor, receptor, generador de baudios, UART de sistema.
- `peripheral/vga/`: tiles, render, sync y top de demostración VGA.
- `top/`: RAM de datos, interconexión MMIO y top del SoC.

Estos testbenches son la base de la validación funcional del diseño y cubren los módulos de CPU, periféricos y top-level del sistema.

### 9.1 Resultados visibles y criterios de éxito

Las figuras muestran las señales y etapas indicadas en cada análisis; algunas capturas son parciales y no incluyen el final de la simulación. El código de cada testbench reporta su aprobación después de completar sus comprobaciones y detiene la prueba con `$fatal` si encuentra una discrepancia. Los mensajes de éxito definidos son:

| Testbench | Resultado visible o comprobado | Indicador de aprobación en el código |
|---|---|---|
| `CPU_P3_tb` | Ejecución de instrucciones RV32I y escritura del valor 123 en la dirección 64. | `CPU_P3: todas las verificaciones pasaron` |
| `j1_input_tb` | Reset, rechazo temporal de la entrada `0x2A` por el filtro anti-rebote y supresión de lectura durante escritura. | `j1_input_tb: PASS` |
| `uart_top_tb` | Reset y comienzo de transmisión del byte `0x5A`; se comprueba que el estado y `tx_pin` no sean desconocidos. | `uart_top_tb: PASS` |
| `vga_top_dut_tb` | Escritura de tiles y verificaciones de sincronismo, cinco colores y blanking. | `VGA_TOP_DUT: 7 checks passed` |

La correspondencia de las señales capturadas con los valores esperados respalda el funcionamiento de las etapas mostradas. La confirmación de que una ejecución completa fue exitosa es el mensaje de aprobación correspondiente, no únicamente la figura de tiempos.

## Bibliografía

#### Referencias
[1] RISC-V International, "RV32I Base Integer Instruction Set, Version 2.1," *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, v20260120. [En línea]. Disponible en: https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html

[2] S. L. Harris y D. Harris, *Digital Design and Computer Architecture: RISC-V Edition*. Cambridge, MA, EE. UU.: Morgan Kaufmann, 2021.

[3] Digilent, "VGA Display Controller." [En línea]. Disponible en: https://digilent.com/reference/learn/programmable-logic/tutorials/vga-display-congroller/start

[4] S. A. Edwards, "Framebuffers and Tiles," CSEE 4840, Columbia University, 2025. [En línea]. Disponible en: https://www.cs.columbia.edu/~sedwards/classes/2025/4840-spring/tiles.pdf

[5] ONPOW, "Push Button Switch Debouncing for PLC and Microcontroller Inputs," 29 sep. 2026. [En línea]. Disponible en: https://onpowbutton.com/news/push-button-switch-debouncing/

[6] ChipVerify, "Verilog Debounce Circuit." [En línea]. Disponible en: https://chipverify.com/verilog/verilog-debounce-circuit

[7] E. Peña y M. G. Legaspi, "UART: A Hardware Communication Protocol Understanding Universal Asynchronous Receiver/Transmitter," *Analog Dialogue*, vol. 54, dic. 2020. [En línea]. Disponible en: https://www.analog.com/en/resources/analog-dialogue/articles/uart-a-hardware-communication-protocol.html

[8] Hasbro, "Battleship." [En línea]. Disponible en: https://www.hasbro.com/common/documents/dad261471c4311ddbd0b0800200c9a66/DC43DE785056900B109B0A81EE470A9E.pdf. [Accedido: 7 dic. 2026].

[9] pySerial, "Short introduction," *pySerial Documentation*. [En línea]. Disponible en: https://pyserial.readthedocs.io/en/latest/shortintro.html

