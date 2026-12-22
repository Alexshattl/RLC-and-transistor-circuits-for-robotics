[RLC and transistor circuits for robotics.md](https://github.com/user-attachments/files/36701546/RLC.and.transistor.circuits.for.robotics.md)
# RLC-and-transistor-circuits-for-robotics
# **Essential RLC and transistor circuits for robotics** 

Dec 11, 2026 · @Alexander Shatalov 

Robots are built from a few dozen circuit patterns that repeat everywhere: a switch to drive a load, a diode to tame an inductor, a capacitor to calm a supply, a divider to read a voltage. This guide draws each one, says what it does and gives starting values. 

## **How to read the schematics** 

Every drawing puts the supply at the top, ground at the bottom and signals entering from the left. Component values are typical starting points for small robots on 5 V to 24 V, not verified for a specific part: recompute them for your motor, battery and microcontroller before building. 

|Symbol|Drawn as|Job in a robot|
|---|---|---|
|Resistor (R)|Zigzag|Limits current, sets bias, forms dividers and RC<br>timing|
|Capacitor (C)|Two parallel plates|Stores charge: decoupling, filtering, timing,<br>snubbing|
|Inductor (L)|Coil|Opposes current changes: filters, and every motor<br>winding is one|
|Diode / Schottky /<br>Zener / TVS|Triangle and bar|One-way current, clamping, protection|
|MOSFET / BJT|Gate (base) plate<br>with a channel|Electronic switch or amplifier, controlled by a small<br>signal|



Two rules explain most of the circuits that follow. First, a capacitor resists voltage change and an inductor resists current change, so each one smooths what the other disturbs. Second, a microcontroller pin can give only a few milliamps, so a transistor always stands between it and anything that moves. 

## **Motor and actuator driving** 

Five circuits cover nearly every motor, relay and solenoid on a robot. 

### **1. Low-side switch with flyback diode** 

A microcontroller pin supplies a few milliamps and a motor needs amps, so a transistor sits between them. A logic-level N-MOSFET (Q1) between the motor and ground acts as the switch: the pin drives the gate and the drain-source path carries the motor current. Rg (about 100 Ω) limits gate charging current and ringing. Rpd (about 10 kΩ) holds the gate low while the pin floats during boot, so the motor never twitches at power-up. With PWM on the gate, the average motor voltage follows the duty cycle. 

The motor is an inductor: when Q1 opens it keeps pushing current, and the drain voltage shoots far above the supply. D1, wired in reverse across the motor, gives that current a loop to circulate in. Use a Schottky diode rated above the motor's stall current. Choose Q1 by its on-resistance at your logic voltage (3.3 V or 5 V), not by its maximum ratings alone. 

A flyback diode gives the motor current a safe path when Q1 turns off 



<!-- Start of picture text -->
+V battery<br>D1 flyback<br>cathode to +V On: current runs from +V through the motor<br>DC motor M<br>and Q1 to ground.<br>Off: the coil keeps pushing current, so it<br>loops up through D1 instead of spiking Q1.<br>Rg 100 Ω<br>PWM—W Q1 logic-level N-MOSFET Rg tames gate ringing; Rpd keeps Q1 offwhile the microcontroller boots.<br>Rpd 10 kΩ<br><!-- End of picture text -->

low-side MOSFET switch with flyback diode 

### **2. H-bridge** 

Four switches arranged as an H let one supply drive a motor in both directions. Turning on the diagonal pair Q1 and Q4 sends current left to right through the motor; Q3 and Q2 reverse it. Both low-side switches on shorts the motor terminals and brakes it. PWM on one switch sets the speed. 

The failure to avoid is shoot-through: if the high and low switch of the same leg conduct together, they short the supply. Drivers prevent it with dead time, a short gap where both are off. Each MOSFET's body diode doubles as a flyback path, which is why bridges need no external diodes at modest currents. For small robots an integrated driver such as the DRV8871 includes the four switches, dead time and current limiting. 

##### Two diagonal pairs of switches reverse the current through the motor 



<!-- Start of picture text -->
+V motor supply<br>G1 Q1 G3 Q3 Forward: Q1 and Q4 on,<br>Q2 and Q3 off.<br>Reverse: Q3 and Q2 on,<br>Q1 and Q4 off.<br>M<br>Brake: both low-side switches on.<br>Never switch on Q1 with Q2, or Q3<br>G2 Q2 G4 Q4 Leave a dead time between switches.with Q4: that shorts the supply.<br><!-- End of picture text -->

H-bridge, four N-MOSFETs and a motor 

### **3. Half-bridge gate driver with bootstrap** 

An N-MOSFET needs its gate roughly 10 V above its source to turn on fully. For a high-side switch the source is the switch node, which rises to the supply voltage, so the gate must go above the supply. The bootstrap circuit does this cheaply: while Q2 is on, the switch node sits near ground and Dboot charges Cboot from Vcc. When Q1 turns on and the node rises, the charged capacitor lifts the driver's high-side supply with it, so the gate stays above the source. 

Chips in the IR2104 family contain the logic, level shifting and dead time. Cboot (typically 0.1 µF to 1 µF) only recharges while the low side conducts, so the high side cannot stay on at 100% duty indefinitely. Three half-bridges make a BLDC motor driver, and two make an H-bridge. 

##### A bootstrap capacitor lets the driver switch the high-side N-MOSFET 



<!-- Start of picture text -->
+V motor supply<br>VB<br>VccI<br>HO Dboot Cboot<br>HIN Q1<br>Half-bridge<br>gate driver<br>Phase output to motor<br>LO<br>LIN Q2<br>While Q2 is on, VS sits near 0 V and Dboot<br>charges Cboot. Cboot then floats the driver<br>above the switch node to turn Q1 on.<br><!-- End of picture text -->

half-bridge with bootstrap gate driver 

### **4. Darlington array (ULN2003)** 

The ULN2003 holds seven Darlington transistor pairs with input resistors, so a 5 V logic pin can switch a relay, a solenoid or one winding of a small stepper motor directly. Each channel sinks roughly 500 mA (approximate; check the datasheet). The COM pin ties internal clamp diodes to the load supply, so these loads need no external flyback diode. 

The price is voltage drop: a Darlington pair loses about 1 V when on, which wastes power and limits it to light loads. Prefer MOSFETs for anything efficient or high-current. 

#### The ULN2003 packs seven low-side switches and clamp diodes in one chip 



<!-- Start of picture text -->
COM pin to +V clamps coil spikes<br>Load +V<br>OUT1<br>GPIO 1 IN1 Relay coil<br>GPIO 2 IN2 ULN2003OUT2 Solenoid<br>Darlington array<br>OUT3<br>GPIO 3 IN3 Stepper coil<br><!-- End of picture text -->

Each output sinks current when its input is high. 

ULN2003 driving three loads 

### **5. RC snubber and motor noise capacitor** 

Fast switching excites the stray inductance and capacitance of wires and motor windings, producing ringing and radio noise that upset sensors and the microcontroller. Two cheap fixes help. A 100 nF ceramic capacitor (C1) soldered directly across a brushed motor's terminals absorbs the brush arcing noise. A resistor and capacitor in series (Rs, Cs) across the switch damp the ringing after turn-off; start with a few nF to 100 nF for Cs and a few ohms to tens of ohms for Rs, then tune while watching the drain waveform on an oscilloscope. 

The snubber turns that ringing energy into heat, roughly: 

<mark>P = C_s \cdot V^{2} \cdot f</mark> 

where V is the supply voltage and f the switching frequency, so check Rs for heating at high PWM rates. 

Small capacitors and an RC snubber take the ringing out of the motor circuit 



<!-- Start of picture text -->
+V<br>C1 100 nF<br>M C1 across the motor terminals shorts<br>brush noise before it radiates.<br>RC snubber Rs and Cs across Q1 damp the ringing<br>that follows each fast switch-off.<br>PWM Q1 Rs<br>Keep the flyback diode from circuit 1<br>in place: the snubber does not replace it.<br>Cs<br><!-- End of picture text -->

motor noise capacitor and RC snubber 

## **Power** 

Five circuits protect the battery, keep the supply clean and give the logic a quiet rail. 

### **6. Reverse-polarity protection** 

A series diode protects against a reversed battery but wastes power: at 10 A, a Schottky dropping 0.5 V burns 5 W. A P-MOSFET in the positive supply line (Q1) does the same job with a drop of only I × Rds(on), usually a few millivolts. With the battery connected correctly, current first flows through the body diode, which lifts the source. The gate, tied to ground by Rg, is then far below the source, so the channel turns fully on and bypasses the body diode. With the battery reversed, the body diode blocks and the gate sits above the source, so Q1 stays off. Choose a MOSFET whose maximum gate-source voltage exceeds the pack voltage, or clamp the gate with a Zener. 

#### A P-MOSFET in the supply line blocks a reversed battery with almost no voltage drop 



<!-- Start of picture text -->
Q1 P-MOSFET Correct polarity: the body diode starts<br>conduction, the gate is pulled below the<br>source, and Q1 turns on with a tiny drop.<br>body diode<br>Rg Reversed battery: the gate sits above the<br>source, so Q1 stays off and blocks current.<br>Battery Robot Rg (about 100 kΩ) ties the gate to ground.<br>load For packs above about 15 V, add a Zener<br>from gate to source to protect the gate.<br><!-- End of picture text -->

P-MOSFET reverse-polarity protection 

### **7. Inrush limiter and soft-start** 

Empty bulk capacitors look like a short circuit when first connected, and the surge can trip a battery protection board or damage a connector. Here Q1 is a high-side P-MOSFET switch with Cg from gate to source and Rg from gate to ground. At power-up Cg holds the gate at the source voltage, so Q1 is off; Cg then charges through Rg and Q1 eases on. The ramp is set by the time constant: 

<mark>\tau = R_g \cdot C_g</mark> 

A few milliseconds to a few tens of milliseconds is a common starting range. Add a small N-MOSFET or a microcontroller pin on the gate if the switch must also turn off on command. 

An RC on the gate turns the switch on slowly so inrush current stays small 



<!-- Start of picture text -->
Q1 P-MOSFET<br>Cg<br>Rg<br>Battery Bulk caps<br>and load<br><!-- End of picture text -->

At power-up Cg holds the gate near the source, so Q1 is off. Cg then charges through Rg and Q1 eases on in about Rg x Cg. The bulk capacitors charge gradually, so a battery protection board does not trip. 

soft-start with an RC on the gate 

### **8. Decoupling, bulk capacitors and LC filter** 

Each switching event draws a sudden current spike that wiring inductance cannot supply quickly, so the supply dips locally. Capacitors close to the load supply those spikes: a 100 nF ceramic at every IC supply pin handles fast, small ones, and 100 µF to 1000 µF of bulk capacitance next to each motor driver handles large, slower ones. For the logic side, an inductor (or ferrite bead) with a capacitor forms a lowpass filter. Set its cutoff well below the PWM frequency: 

<mark>f_c = \frac{1}{2\pi\sqrt{L C}}</mark> 

With L1 = 47 µH and C1 = 47 µF the cutoff is about 3.4 kHz. Pick an inductor rated for the logic current, and avoid very high-Q combinations that ring when the supply steps. 

#### Capacitors at the driver and an LC filter keep motor noise off the logic 



<!-- Start of picture text -->
Motor supply, noisy<br>Motor<br>Cbulk 470 μF driver<br>Cdec 100 nF<br>Pack L1 47 μH<br>MCU, sensors<br>C1 47 μF<br><!-- End of picture text -->

Cbulk supplies the driver current spikes; Cdec sits at the supply pin and cuts fast noise. 

L1 and C1 form a low-pass filter that keeps motor noise off the logic supply. 

decoupling, bulk capacitors and LC filter 

### **9. Linear regulator with a pass transistor** 

A Zener diode sets a voltage but supplies only milliamps. An NPN emitter follower (Q1) multiplies that by the transistor's current gain: the Zener holds the base, the emitter follows about 0.7 V below it, and Q1 carries the load current. Choose Rb so that the Zener stays in regulation after the base current is taken. The same idea adds current capability to a small regulator for servo or sensor rails. 

Q1 turns the difference between input and output voltage into heat, so give it a heatsink for larger loads. When the drop is large, a buck converter wastes far less energy. 

#### An emitter-follower pass transistor turns a Zener reference into a stiff supply 



<!-- Start of picture text -->
Vin<br><!-- End of picture text -->



<!-- Start of picture text -->
Rb The Zener holds the base at voltage Vz.<br>Q1 follows, so Vout is about Vz - 0.7 V.<br>Q1 NPN Q1 carries the load current; the Zener<br>supplies only the small base current.<br>Dz Zener<br>Q1 dissipates (Vin - Vout) x I as heat.<br>Vout<br>Cout<br><!-- End of picture text -->

Zener and NPN pass-transistor regulator 

### **10. Battery voltage divider** 

A microcontroller ADC reads only up to its supply voltage, typically 3.3 V, so a battery pack must be scaled down before it reaches the pin: 

<mark>V_{out} = V_{bat} \cdot \frac{R_2}{R_1 + R_2}</mark> 

For a 12.6 V pack (three Li-ion cells) with R1 = 30 kΩ and R2 = 10 kΩ, the pin sees 3.15 V. Large resistor values keep the drain on the battery small, and a small capacitor (C1) at the pin smooths noise and gives the ADC's sampling capacitor a low-impedance source. Leave a margin so a freshly charged pack or a regenerative spike cannot push the pin above its limit. 

#### A resistor divider scales the battery voltage into the ADC range 



<!-- Start of picture text -->
Vbat<br><!-- End of picture text -->



<!-- Start of picture text -->
R1 30 kΩ<br>The divider scales the pack voltage into<br>the ADC range, here 12.6 V to 3.15 V.<br>MCU ADC Keep R1 + R2 large so little battery<br>current is wasted; C1 smooths noise and<br>R2 10 kΩ<br>C1 100 nF gives the ADC a steady source.<br><!-- End of picture text -->

battery voltage divider for an ADC 

## **Signal and sensing** 

Six circuits turn real-world signals into clean voltages a microcontroller can trust. 

### **11. RC low-pass filter** 

A resistor and a capacitor pass slow signals and attenuate fast ones. Placed in front of an ADC pin, the filter removes noise and PWM ripple and prevents aliasing: frequencies above half the sampling rate fold back as false readings, so the cutoff should sit below that limit. 

<mark>f_c = \frac{1}{2\pi R C}</mark> 

The values in the drawing give about 160 Hz. Keep R low enough that the ADC input current does not distort the reading. The same circuit turns a PWM output into a smooth average voltage when the cutoff is far below the PWM frequency. 

An RC low-pass filter passes the signal and removes fast noise before the ADC 

R 10 kΩ Signals slower than the cutoff pass; faster Signal MCU ADC noise and PWM ripple are attenuated. source R 10 kΩ with C 100 nF cuts off near 160 Hz. C 100 nF Keep R small enough that the ADC input current does not distort the reading. 

RC low-pass filter before an ADC 

### **12. RC switch debouncer** 

A mechanical switch makes and breaks contact several times within a few milliseconds. The pull-up Rpu holds the line high; pressing the switch discharges C, and releasing it recharges C slowly through Rpu, so the voltage ramps instead of chattering. A Schmitt-trigger buffer then turns the slow ramp into one clean edge, because its two thresholds differ and it ignores small ripples. Rpu × C is 1 ms here; raise C to 1 µF for about 10 ms, which suits most limit switches and bumpers. 

#### An RC and a Schmitt buffer turn a bouncing switch into one clean edge 



<!-- Start of picture text -->
+3V3<br>Rpu 10 kΩ<br>MCU input<br>C 100 nF<br>Schmitt buffer<br>Switch<br><!-- End of picture text -->

C smooths the contact bounce; the Schmitt buffer turns the slow edge into one clean transition. Many microcontroller inputs already have Schmitt triggers, so the RC alone often does the job. 

RC switch debouncer with Schmitt buffer 

### **13. Pull-ups and bidirectional level shifter** 

Buses such as I²C are open-drain: devices only pull the line low, and a pull-up resistor lifts it high. The pull-up value sets the rise time: 2.2 kΩ to 10 kΩ is typical, with smaller values giving faster edges and drawing more current. 

Mixing 3.3 V and 5 V devices needs a level shifter. One BSS138 N-MOSFET per line does it in both directions. Its gate sits at 3.3 V, its source faces the 3.3 V side and its drain the 5 V side. When the 3.3 V side pulls low, the gate-source voltage rises and Q1 conducts, pulling the 5 V side low. When the 5 V side pulls low, the body diode drags the source down, Q1 turns on and the 3.3 V side follows. Use it for I²C and other open-drain lines, not for fast push-pull signals. 

##### One small N-MOSFET and two pull-ups shift logic levels in both directions 



<!-- Start of picture text -->
+5 V<br>+3.3 V<br>Rpu 10 kΩ Rpu 10 kΩ<br>Sensor<br>5V<br>Q1 BSS138<br>MCU<br>3.3 V<br><!-- End of picture text -->

The 3.3 V side pulls low: Q1 turns on and pulls the 5 V side low too. The 5 V side pulls low: the body diode drags the source down, Q1 turns on, and the 3.3 V side follows. Both pull-ups hold the lines high when idle. This pair suits I2C and other open-drain buses. 

pull-ups and BSS138 level shifter 

### **14. Current sensing with a shunt** 

Measuring motor current lets firmware limit torque, detect a stall and protect the battery. A low-value resistor (the shunt) in the ground path converts current to voltage: 

##### <mark>V = I \cdot R_{shunt}</mark> 

At 3 A, a 0.05 Ω shunt drops 150 mV and dissipates 0.45 W, so use a power-rated resistor. A currentsense amplifier or an INA219-type chip scales that small voltage up for the ADC. Low-side sensing is simplest, but it lifts the motor's ground by the drop; high-side sensing avoids that and needs an amplifier rated for the common-mode voltage. 

A shunt resistor and amplifier turn motor current into a voltage the ADC can read 



<!-- Start of picture text -->
+V<br>Motor current flows through Rshunt,<br>M creating a small voltage: V = I x Rshunt.<br>The amplifier scales that voltage up for<br>the ADC, so firmware can limit current<br>and detect a stalled motor.<br>PWM Q1<br>IN+<br>Current-sense<br>Rshunt 0.05 Ω MCU ADC<br>amplifier<br>IN-<br><!-- End of picture text -->

shunt resistor current sensing 

### **15. Wheatstone bridge** 

Strain gauges, load cells and thermistors change resistance by tiny fractions of a percent, too little to read with a simple divider. A Wheatstone bridge puts two dividers side by side and reads the difference between their midpoints, so the common part of the signal cancels and only the change remains: 

<mark>V_{out} = V_{exc}\left(\frac{R_x}{R_3 + R_x} - \frac{R_2}{R_1 + R_2}\right)</mark> 

With all four resistors equal, Vout is zero. When Rx changes, the bridge unbalances and Vout moves in proportion. An instrumentation amplifier, or a load-cell chip such as the HX711, boosts the millivolt-level difference and rejects noise common to both legs. 

#### A Wheatstone bridge turns a small resistance change into a differential voltage 



<!-- Start of picture text -->
Vexc<br>R1 R3<br>IN-<br>Amplifier<br>and ADC<br>IN+<br>Z<br>R2 Rx sensor<br><!-- End of picture text -->

Balanced, Vout is zero. When the sensor Rx changes, the bridge unbalances and Vout moves in proportion. The small differential voltage is amplified before the ADC, and noise common to both legs is rejected. 

Wheatstone bridge with differential amplifier 

### **16. IR emitter and phototransistor** 

This pair detects lines, edges and nearby obstacles. The LED (D1) is driven through R1 and switched by Q1. The phototransistor (Q2) conducts more collector current the more reflected infrared reaches it, which pulls the sense node low through R2. A black line reflects less than a white floor, so the node voltage tells them apart. 

Ambient light, especially sunlight and lamps, adds an offset. Modulate the LED at a known frequency and filter for it, or compare readings with the LED on and off, so only your own light is measured. Set R1 for the LED's rated current and R2 so the sense node swings across most of the ADC range. 

An IR LED and a phototransistor sense reflected light for lines and obstacles 



<!-- Start of picture text -->
+V<br>R1 R2<br>D1IR LED<br>MCU input<br>reflected IR light<br>Q2 phototransistor<br>MOD Q1<br><!-- End of picture text -->

Reflected IR lets the phototransistor conduct, which pulls the sense node low. Modulate the LED at a known frequency and filter for it, so sunlight and room lamps are ignored. 

IR LED and phototransistor sensor 

## **Protection and isolation** 

Four circuits keep noise, surges and wiring mistakes away from the microcontroller. 

### **17. Optocoupler isolation** 

Motors and long cables inject noise and ground bounce that can reset a microcontroller. An optocoupler places an LED and a phototransistor in one package with an insulating gap between them. The microcontroller drives the LED through R1, and the light switches the phototransistor on the other side, which has its own supply and ground. The signal crosses; the electrical noise does not. 

Common optocouplers are slow, typically tens of kilohertz, so use a faster digital isolator for high-speed PWM or serial data. Set the LED current from the datasheet's current transfer ratio so the output reaches a clean logic low. 

An optocoupler passes the signal as light so the two grounds stay separate 



<!-- Start of picture text -->
+12 V<br>Rpu 4.7 kΩ<br>R1 330 Ω Gate driver<br>Optocoupler<br>input<br>MCU pin<br>Logic ground oond<br>Isolation barrier<br><!-- End of picture text -->

Only light crosses the barrier, so motor noise and ground bounce never reach the microcontroller. 

optocoupler isolation 

### **18. Input protection: TVS, series resistor and clamp diodes** 

Anything that leaves the board can bring back static discharge, voltage spikes or a wrongly wired supply. Three parts in series defend a pin. A TVS diode at the connector shunts large ESD and surge pulses to ground, so pick a breakdown voltage above the normal signal level. A series resistor Rs limits the current that follows. Two clamp diodes, one to the supply and one to ground, catch the pin when it rises above 3.3 V or falls below ground. 

Many microcontrollers have clamp diodes built in, but their current rating is small, which is why Rs is needed: choose it so the clamp current stays within the pin's rated limit at the worst-case input. A Zener diode from the pin to ground does a similar job for a single over-voltage limit, for example keeping a 5 V sensor output below 3.3 V. 

#### A TVS, a series resistor and two clamp diodes keep a GPIO pin inside its limits 



<!-- Start of picture text -->
+3.3 V<br>太D1<br>Rs 1 kΩ<br>External<br>MCU pin<br>signal<br>太TVS<br>太D2<br><!-- End of picture text -->

The TVS absorbs large ESD and surge energy at the connector. 

Rs limits the current into the clamp diodes, which hold the pin between ground and 3.3 V. 

TVS, series resistor and clamp diodes on a GPIO 

### **19. TVS and Zener clamp on the supply input** 

A supply connector can see hot-plug spikes, inductive kickback from long leads and surges from other loads. A fuse or polyfuse (F1) opens if a fault lasts. A TVS diode across the input clips fast spikes above its breakdown voltage, which should sit above the highest normal supply voltage and below the rating of everything downstream. For a sensitive rail, a series resistor R1 and a Zener diode to ground clamp the voltage near the Zener value. Size R1 so the Zener current stays within its power rating at the highest input voltage, where the Zener dissipates P = Vz × I. 

#### A TVS and a Zener clamp stop supply surges before they reach sensitive parts 



<!-- Start of picture text -->
F1 R1<br>Supply W Sensitive<br>in circuit<br>TVS 大Dz Zener<br><!-- End of picture text -->

The TVS clips fast surges and the fuse opens if a fault lasts. R1 and the Zener then hold the rail near Vz. 

fuse, TVS and Zener clamp on a supply input 

### **20. LED current: resistor and current mirror** 

The simplest LED drive is a resistor, with the current set by the supply: 

##### <mark>R = \frac{V_{supply} - V_{LED}}{I_{LED}}</mark> 

That current changes whenever the supply does, which matters for IR emitters whose range depends on brightness and for LEDs on a sagging battery. A current mirror fixes this. Q1 is wired as a diode, so Rset sets its current. Q2 sees the same base-emitter voltage and copies that current through the LED. Use a matched dual transistor, or keep the two close together at the same temperature, so the copy is accurate. For simple status LEDs, the resistor is enough. 

#### A current mirror holds LED current steady as the supply voltage changes 



<!-- Start of picture text -->
+V<br>Rset LED<br>Q1 is wired as a diode, so Rset sets its<br>current: I = (V - 0.7 V) / Rset.<br>Q2 has the same base-emitter voltage, so it<br>Q1 Q2 copies that current through the LED, even<br>when the supply voltage changes.<br><!-- End of picture text -->

two-transistor current mirror driving an LED 

## **Learning path and pre-power checklist** 

Build the circuits in this order, because each step reuses the ones before it. Circuit numbers refer to the headings above. 

Before first power-up, check every item: 

- ☐ Every motor, relay and solenoid has a flyback diode or clamp. 

- ☐ Every gate has a pull-down so loads stay off while the microcontroller boots. 

- ☐ Every IC has a 100 nF capacitor at its supply pin, and every motor driver has a bulk capacitor. 

   - The battery input has reverse-polarity protection. 

- ☐ 

- ☐ Every pin that leaves the board has a series resistor and clamp. 

   - Every bridge has dead time between high-side and low-side switching. 

- ☐ 

- ☐ The heat in every transistor, resistor and regulator is estimated, using P = I² × R or (Vin - Vout) × I. 

