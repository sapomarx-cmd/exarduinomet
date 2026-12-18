# [Proximity in the dark]

> An interactive light object that translates human connection into a strip of light, where two points search for each other until proximity sparks a shared flash.



![Fotografia principal do protótipo](media/foto-principal.jpg)

**Dupla:** [Marta Saporiti] · [Tamara Payer]\
**Turma:** [TJ]\
**Design de Inovação · Exercício Final de Computação Física · ESELx 2026/27**

---

## a) Conceito / Motivação

An interactive object designed to transform a simple gesture like turning a rotary potentiometer, into a visual challenge. 
The object displays a fixed light target along a 30-LED strip and challenges the user to align a moving light cursor with it.
Is an expressive interactive object that reflects on human connections.
Inside a stripe of 30 LEDs, two points of light exist in isolation: one is a fixed presence waiting somewhere along the stripe, and the other is guided by the user through a rotary potentiometer.
As the user turns the potentiometer, they physically navigate the space between separation and closeness. When the two points finally meet—reaching true proximity the entire stripe erupts in a bright white pulse, celebrating the connection before the cycle begins again in a new, unexpected place.


## b) Referências

[Referências conceptuais, artísticas e de design que sustentam o conceito. Para cada uma: link ou imagem + uma frase sobre o que se retira dela.]

- Scott Snibbe — Boundary Functions (1998) (https://www.snibbe.com/projections/boundaryfunctions) 
Explores personal space and human connection through projected light, showing that distance and boundaries only exist in relation to another presence. 
In the same way, our LED stripe turns invisible distance and proximity between two points into a tangible luminous encounter.


![Referência visual](media/referencia-01.jpg)

## c) Inputs / Outputs

### Componentes

| Component | Quantity | Role in the project | Input / Output |
|-----------|---------:|---------------------|----------------|
| Arduino UNO | 1 | Microcontroller (MCU) that reads the dial, tracks proximity, and controls the LED strip | — |
| Rotary Angle Sensor (Potentiometer) | 1 | Senses the user's manual rotation (`0` to `1023`) to guide the searching point of light | Input |
| Adafruit NeoPixel LED Strip (30 LEDs arranged in a strip) | 1 | Displays the two searching points in the dark and the white flash of connection | Output |
| Breadboard, jumper wires, and USB cable | — | Electrical connections and 5V power supply | — |


## Esquema do circuito

![Circuit schematic](media/esquema.png)

| Arduino Pin | Connected to |
|-------------|--------------|
| `A1` | Signal pin of the Rotary Angle Sensor (`ROTARY_ANGLE_SENSOR`) |
| `4` | Data input (`DIN`) of the 30-LED NeoPixel circle (`LED_PIN`) |
| `A0` | Left unconnected (floating pin used to seed `randomSeed()` with electrical noise) |
| `5V` / `GND` | Power supply for the rotary sensor and the NeoPixel strip |

## d) MCU + Algoritmo

### Como funciona

In **`setup()`** (runs once at startup):
1. Starts serial communication at `9600` baud and configures pin `A1` as an `INPUT`.
2. Initializes the 30-LED `Adafruit_NeoPixel` circle (`NEO_GRB + NEO_KHZ800`) and sets its brightness to `150` (out of `255`), balanced for viewing in the dark.
3. Seeds the random number generator using `randomSeed(analogRead(A0))` so each encounter starts from a new, unpredictable position.
4. Places the first waiting point (`targetPos`) randomly along the circle (`0` to `29`).
In **`loop()`** (runs continuously with a `30 ms` pause per cycle):
1. Reads the analog value from `ROTARY_ANGLE_SENSOR` (`A1`, range `0–1023`).
2. Maps that value onto the 30-LED circle (`0–29`) using `map(sensor_value, 0, 1023, 0, NUMPIXELS - 1)` to position the user's point (`cursorPos`).
3. Clears the ring and illuminates both `targetPos` and `cursorPos` in magenta (`RGB: 255, 0, 50`) so the two points stand out in the dark.
4. Checks for **proximity / connection**: when `cursorPos == targetPos`, all 30 LEDs flash white (`RGB: 255, 255, 255`) 4 times (`300 ms` on, `300 ms` off), symbolizing the moment of connection, before generating a new `targetPos` for the next search.

```text
READ sensor_value from A1 (0 to 1023)
MAP sensor_value to cursorPos along the LED circle (0 to 29)
CLEAR circle
LIGHT UP targetPos (255, 0, 50) AND cursorPos (255, 0, 50)

IF cursorPos == targetPos   // Connection / proximity reached
THEN
    REPEAT 4 times:
        FILL all 30 LEDs with white (255, 255, 255) for 300 ms
        CLEAR all LEDs for 300 ms
    GENERATE new random targetPos (0 to 29)
WAIT 30 ms
```

### Calibração

Values read from the Rotary Angle Sensor (`A1`) and how they map onto the 30-LED circle:

| Situation | Value read (`A1`) | Mapped LED (`cursorPos`) |
|-----------|------------------:|-------------------------:|
| Dial turned fully counterclockwise (min) | `0` | LED `0` |
| Dial centered (midpoint) | `~512` | LED `14`–`15` |
| Dial turned fully clockwise (max) | `1023` | LED `29` |
| **Chosen threshold (connection / proximity)** | **Dynamic** | **`cursorPos == targetPos`** |

### Código

O código está em [`src/main.cpp`](src/main.cpp) (projeto PlatformIO) e está comentado.

## Registo do protótipo

[Fotografias do protótipo e vídeo de demonstração (máx. 60 s).]

![Protótipo em uso](media/prototipo-01.jpg)

**Vídeo:** [link para YouTube / Vimeo, ou ficheiro em `media/`]

## Processo

- Iteration 1: Assembled the rotary angle sensor and the 30-LED NeoPixel strip on a breadboard to test the analog readings and make sure `map()` moved the light point smoothly across all 30 LEDs.
- Iteration 2: Arranged the LED strip into a circle and refined the visual experience for the dark: set both searching points to magenta (`255, 0, 50`), adjusted brightness to `150` and loop delay to `30 ms` for fluid movement, and added the 4-flash white pulse (`255, 255, 255`) to mark the moment of proximity before generating a new target.

## Uso de IA

Gemini was used to help structure, translate, and write the documentation in this `README.md` based on the Arduino code and concept developed by the pair.

---

## Como reproduzir este projeto

1. Clonar o repositório e abri-lo no VSCode com a extensão **PlatformIO** (**PIO Home → Projects → Add Existing**).
2. Montar o circuito segundo o [esquema](#esquema-do-circuito).
3. Ligar o Arduino por USB e fazer **Upload**.
4. Abrir o **Serial Monitor** (9600 baud) para ver os valores lidos.

Guia completo: [Computação Física com Arduino](https://hacktoimprove.com/classes/Recursos/ComputacaoFisicaArduino/)