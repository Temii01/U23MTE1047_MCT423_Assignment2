# U23MTE1047_MCT423_Assignment2
# Arduino Button-Controlled LEDs: Single Board (Wokwi) and Two-Board Serial Communication (Tinkercad)

**Course:** Artificial Intelligence
**Name:** UTHMAN MARIAM 
**Student ID:** U23MTE1047
**Date:** December 7, 2026.

## Overview

Four push buttons (Move, Left, Right, Stop) control four LEDs that represent the wheels of a small vehicle. LEDs A and B are the front wheel and LEDs C and D are the back wheel.

| Part | What it does | Simulator |
|------|--------------|-----------|
| **Part A** | One Arduino Uno reads the buttons and drives the LEDs directly | [Wokwi](https://wokwi.com) |
| **Part B** | Arduino 1 reads the buttons and transmits a command over serial. Arduino 2 receives it and lights the LEDs | [Tinkercad Circuits](https://www.tinkercad.com) |

## Truth Table

| Button | Char sent (Part B) | A | B | C | D | Meaning |
|--------|--------------------|---|---|---|---|---------|
| S (Stop) | `S` | 0 | 0 | 0 | 0 | All LEDs off |
| L (Left) | `L` | 0 | 1 | 0 | 1 | B and D on |
| R (Right) | `R` | 1 | 0 | 1 | 0 | A and C on |
| M (Move) | `M` | 1 | 1 | 1 | 1 | All LEDs on |

## Pin Assignment

| Component | Pin |
|-----------|-----|
| LED A / B / C / D | 13 / 12 / 11 / 10 |
| Button M / L / R / S | 6 / 7 / 8 / 9 |
| Serial link (Part B) | Arduino 1 Tx (pin 1) to Arduino 2 Rx (pin 0), plus a common GND |

Buttons are wired to GND and use `INPUT_PULLUP`, so a pressed button reads `LOW`. Each LED has a 220 ohm resistor.

## Part A: Single Arduino (Wokwi)

### Steps

1. Open wokwi.com and create a new **Arduino Uno** project.
2. Add 4 pushbuttons, 4 LEDs and 4 resistors (220 ohm) using the blue **+** button.
3. Wire LEDs A to D through resistors to pins 13, 12, 11, 10, with all cathodes to GND.
4. Wire buttons M, L, R, S between pins 6, 7, 8, 9 and GND.
5. Paste the code below into `sketch.ino` and press **Play**.

### Code

```cpp
// Part A: single Arduino, buttons control LEDs
// Outputs (LEDs): A,B = front wheel, C,D = back wheel
const int A = 13;
const int B = 12;
const int C = 11;
const int D = 10;

// Buttons (wired to GND, so pressed = LOW)
const int btnM = 6;  // Move
const int btnL = 7;  // Left
const int btnR = 8;  // Right
const int btnS = 9;  // Stop

void setup() {
  pinMode(A, OUTPUT);
  pinMode(B, OUTPUT);
  pinMode(C, OUTPUT);
  pinMode(D, OUTPUT);

  pinMode(btnM, INPUT_PULLUP);
  pinMode(btnL, INPUT_PULLUP);
  pinMode(btnR, INPUT_PULLUP);
  pinMode(btnS, INPUT_PULLUP);
}

void loop() {
  int mState = digitalRead(btnM);
  int lState = digitalRead(btnL);
  int rState = digitalRead(btnR);
  int sState = digitalRead(btnS);

  if (mState == LOW) {          // M: 1 1 1 1
    setLEDs(HIGH, HIGH, HIGH, HIGH);
  } else if (lState == LOW) {   // L: 0 1 0 1
    setLEDs(LOW, HIGH, LOW, HIGH);
  } else if (rState == LOW) {   // R: 1 0 1 0
    setLEDs(HIGH, LOW, HIGH, LOW);
  } else {                      // S or nothing pressed: 0 0 0 0
    setLEDs(LOW, LOW, LOW, LOW);
  }
}

void setLEDs(int a, int b, int c, int d) {
  digitalWrite(A, a);
  digitalWrite(B, b);
  digitalWrite(C, c);
  digitalWrite(D, d);
}
```

## Part B: Two Arduinos (Tinkercad)

### Steps

1. Open tinkercad.com, go to **Circuits**, and create a new circuit.
2. Place two Arduino Uno boards. Wire the buttons to Arduino 1 and the LEDs (with resistors) to Arduino 2 using the pins above.
3. Connect **Arduino 1 Tx (pin 1)** to **Arduino 2 Rx (pin 0)**, and connect the two GND pins together.
4. For each Arduino, open **Code**, switch to **Text**, and paste the matching sketch below.
5. Click **Start Simulation** and press the buttons.

The original board design uses wireless modules between the Arduinos. Tinkercad has none, so the link is simulated with a direct Tx-to-Rx wire. The logic is the same.

### Arduino 1: Buttons (Transmitter)

```cpp
// Part B, Arduino 1: reads buttons and transmits a command over serial
const int btnM = 6;  // Move
const int btnL = 7;  // Left
const int btnR = 8;  // Right
const int btnS = 9;  // Stop

char lastSent = 0;

void setup() {
  Serial.begin(9600);
  pinMode(btnM, INPUT_PULLUP);
  pinMode(btnL, INPUT_PULLUP);
  pinMode(btnR, INPUT_PULLUP);
  pinMode(btnS, INPUT_PULLUP);
}

void loop() {
  char cmd = 'S';  // default: stop

  if (digitalRead(btnM) == LOW) cmd = 'M';
  else if (digitalRead(btnL) == LOW) cmd = 'L';
  else if (digitalRead(btnR) == LOW) cmd = 'R';
  else if (digitalRead(btnS) == LOW) cmd = 'S';

  // Only transmit when the command changes
  if (cmd != lastSent) {
    Serial.write(cmd);
    lastSent = cmd;
  }
}
```

### Arduino 2: LEDs (Receiver)

```cpp
// Part B, Arduino 2: receives a command over serial and sets the LEDs
const int A = 13;
const int B = 12;
const int C = 11;
const int D = 10;

void setup() {
  Serial.begin(9600);
  pinMode(A, OUTPUT);
  pinMode(B, OUTPUT);
  pinMode(C, OUTPUT);
  pinMode(D, OUTPUT);
}

void loop() {
  if (Serial.available() > 0) {
    char cmd = Serial.read();

    if (cmd == 'M')      setLEDs(HIGH, HIGH, HIGH, HIGH);
    else if (cmd == 'L') setLEDs(LOW, HIGH, LOW, HIGH);
    else if (cmd == 'R') setLEDs(HIGH, LOW, HIGH, LOW);
    else if (cmd == 'S') setLEDs(LOW, LOW, LOW, LOW);
  }
}

void setLEDs(int a, int b, int c, int d) {
  digitalWrite(A, a);
  digitalWrite(B, b);
  digitalWrite(C, c);
  digitalWrite(D, d);
}
```

## Demo Videos

- Part A (Wokwi): `videos/part-a-wokwi.mp4`
- Part B (Tinkercad): `videos/part-b-tinkercad.mp4'

## Full Report

See uploaded report for the full write-up, including procedure, results and discussion.
