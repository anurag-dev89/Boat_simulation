# RiverBoat wiring guide (ESP32 + 1 L298N + relay conveyor)

**Golden rules**
1. Wire everything with the battery **disconnected**. Connect the battery last.
2. All grounds (battery -, L298N GND, LM2596 IN-/OUT-, ESP32 GND, relay GND, sensor GND) must be joined together.
3. Set the LM2596 to **5.0 V with a multimeter before** connecting it to the ESP32 or relay.
4. Never power the ESP32 from the L298N's 5 V pin.
5. Do not connect the battery to the boat until the 5 A fuse is installed.
6. When the ESP32 is plugged into USB for programming, disconnect the LM2596 5 V wire from the ESP32 VIN pin (do not feed 5 V from two sources).

---

## 1. Power

```
Battery + (2 cells in series, 7.4-8.4 V)
   |
 [5 A FUSE]
   |
 [ROCKER SWITCH]
   |
   +----> L298N  "+12V" terminal (middle terminal block, labelled 12V)
   +----> LM2596 IN+
   +----> Relay module COM  (conveyor power, see section 4)

Battery - ----> L298N GND, LM2596 IN-, ESP32 GND, and the conveyor motor return (section 4)

LM2596 OUT+ (5.0 V) ----> ESP32 VIN  and  Relay module VCC  and  HC-SR04 VCC
LM2596 OUT- ----------> ESP32 GND (any GND pin), Relay GND, HC-SR04 GND
```

2-cell holder: cell 1 + and cell 2 - are the pack terminals; the holder joins cell 1 - to cell 2 + internally. Check the pack reads about 7.4-8.4 V before wiring it in.

---

## 2. Propulsion motors -> L298N

Remove the **ENA and ENB jumper caps** from the L298N so PWM speed control works. Leave the 5V-EN jumper as it is.

| L298N pin | Connect to |
|---|---|
| ENA | ESP32 GPIO 25 |
| IN1 | ESP32 GPIO 26 |
| IN2 | ESP32 GPIO 27 |
| IN3 | ESP32 GPIO 32 |
| IN4 | ESP32 GPIO 33 |
| ENB | ESP32 GPIO 13 |
| GND | Battery - / common ground |
| +12V | Battery + (after fuse and switch) |

| L298N output | Motors |
|---|---|
| OUT1 / OUT2 (channel A) | Left-front AND left-rear motors, wired in **parallel** |
| OUT3 / OUT4 (channel B) | Right-front AND right-rear motors, wired in **parallel** |

Parallel means: both motors' red wires join to OUT1, both black wires join to OUT2 (same for the right side). Use identical motors. Join wires by twisting + soldering + heat shrink, or two wires per screw terminal.

If a side drives the wrong way, either swap its two motor wires or set `LEFT_INVERT` / `RIGHT_INVERT` to `true` in the code.

---

## 3. Sensors

### HC-SR04 ultrasonic (waste detection, at the conveyor intake)

| HC-SR04 pin | Connect to |
|---|---|
| VCC | LM2596 OUT+ (5 V) |
| GND | Common ground |
| TRIG | ESP32 GPIO 5 |
| ECHO | Voltage divider -> ESP32 GPIO 34 |

ECHO divider (protects the ESP32, which is 3.3 V only), using three 1 kOhm resistors:

```
HC-SR04 ECHO --[1k]--+---- ESP32 GPIO 34
                     |
                    [1k]
                     |
                    [1k]
                     |
                    GND
```

Output = 5 V x 2k / (1k + 2k) = 3.3 V.

### IR obstacle sensor (bin FULL / EMPTY, on the bin wall)

| IR pin | Connect to |
|---|---|
| VCC | ESP32 **3V3** pin |
| GND | Common ground |
| OUT | ESP32 GPIO 35 |

The module outputs LOW when it sees something (bin FULL). Turn the small blue trimmer on the module to set the detection distance (about 3-5 cm across the bin). Shade it from direct sunlight.

---

## 4. Conveyor (2 BO motors via relay)

Relay module (1-channel, 5 V, active LOW):

| Relay pin | Connect to |
|---|---|
| VCC | LM2596 OUT+ (5 V) |
| GND | Common ground |
| IN | ESP32 GPIO 18 |
| COM | Battery + (after fuse and switch) |
| NO (normally open) | Conveyor motor A + |

Motors in **series**:

```
Relay NO ---> Motor A (+)
              Motor A (-) ---> Motor B (+)
                               Motor B (-) ---> Battery -
```

Diode across the two motors (flyback protection), 1N5819:

```
Stripe (cathode)  ->  the end connected to Relay NO / Motor A (+)
Other end (anode) ->  the end connected to Battery - / Motor B (-)
```

Put both motors on the **same roller shaft** (one at each end) so they turn together. If the belt is too slow or stalls with series wiring, change to parallel wiring and ask for the series-diode voltage-drop version.

---

## 5. Optional battery voltage monitor

Only if you want the low-battery cutoff (set `USE_BATTERY_CUTOFF true` in the code):

```
Battery + (after switch) --[10k]--+---- ESP32 GPIO 36
                                  |
                                [4.7k]
                                  |
                                 GND
```

8.4 V becomes about 2.7 V at the pin, which is safe. Compare the page reading with a multimeter and adjust `BATT_CAL`.

---

## 6. Pin summary

| ESP32 pin | Function |
|---|---|
| 25 | L298N ENA (left speed) |
| 26 | L298N IN1 |
| 27 | L298N IN2 |
| 13 | L298N ENB (right speed) |
| 32 | L298N IN3 |
| 33 | L298N IN4 |
| 18 | Relay IN (conveyor) |
| 5 | HC-SR04 TRIG |
| 34 | HC-SR04 ECHO (via divider) |
| 35 | Bin IR OUT |
| 36 | Battery divider (optional) |
| VIN | 5 V from LM2596 |
| 3V3 | IR sensor VCC |
| GND | Common ground |

---

## 7. Upload the code

1. Install Arduino IDE. In File > Preferences add the ESP32 board URL, then install **"esp32 by Espressif Systems"** in Boards Manager.
2. Tools > Board > **ESP32 Dev Module**. Select your COM port.
3. Open `boat_firmware.ino`, click Upload. If it hangs on "Connecting...", hold the **BOOT** button on the board until upload starts.
4. Open Serial Monitor at **115200** baud. You should see the Wi-Fi name and `http://192.168.4.1`.

---

## 8. Test in this order (battery disconnected until step 4)

1. **ESP32 + Wi-Fi (USB only):** phone joins **RiverBoat** (password `boat12345`), open `192.168.4.1`. Page loads, status updates.
2. **Sensors (USB only):** wave your hand 10-20 cm in front of the HC-SR04: distance changes and "WASTE!" appears. Put something in front of the bin IR sensor for 2 seconds: bin shows FULL.
3. **Relay (USB only, LM2596 5 V to relay VCC):** press Conveyor. The relay clicks on and off. If it stays on, check `RELAY_FLOAT_OFF`.
4. **Add the battery (fuse installed, boat lifted so wheels are in the air):** test Fwd, Back, Left, Right. Check each side spins the correct way. Release a button: motors stop. Close the page: motors stop within about 4 seconds.
5. **Conveyor:** run it dry, then with small items.
6. **Auto-collect:** turn it on, hold an object about 10 cm in front of the HC-SR04: conveyor should run for 10 s and stop.
7. Only then test in the tub, tethered.

---

## 9. Things you can tune in the code

| Setting | Meaning |
|---|---|
| `WASTE_TRIGGER_CM` | Distance that counts as waste (default 20) |
| `WASTE_HITS_NEEDED` | Consecutive readings needed (default 3) |
| `CONVEYOR_RUN_MS` | Auto-collect run time (default 10 s) |
| `DEFAULT_SPEED_PCT` | Starting speed |
| `BIN_CONFIRM_MS` | How long the bin sensor must stay steady |
| `LEFT_INVERT`, `RIGHT_INVERT` | Fix reversed motor direction |
| `BIN_ACTIVE_LEVEL` | Change to `HIGH` if your IR module outputs HIGH when it sees something |

---

## 10. Troubleshooting

| Problem | Fix |
|---|---|
| ESP32 resets when motors start | Add a 470-1000 uF capacitor across ESP32 VIN and GND. Check the LM2596 is still at 5.0 V and wires are thick enough |
| Page says "No connection to boat" | Phone dropped the Wi-Fi (no internet on it). Stay connected when asked |
| Motors do not move | Check ENA/ENB jumpers are removed and wired to GPIO 25/13, battery is connected, speed slider is above 40 |
| Boat only turns / goes backwards | Set `LEFT_INVERT` / `RIGHT_INVERT`, or swap motor wires |
| Distance always `--` | Check TRIG/ECHO wiring and the divider; HC-SR04 needs 5 V |
| Bin always FULL | Turn the IR trimmer down, shade it from sunlight, or change `BIN_ACTIVE_LEVEL` |
| Relay always on | Keep `RELAY_FLOAT_OFF true`, or check the module is really active-LOW |
| Random waste detections on water | Aim the HC-SR04 slightly upward, raise `WASTE_HITS_NEEDED` |
