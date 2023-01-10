# <span id="anchor"></span><span id="anchor-1"></span>Introduction

During the Wetropolis project <https://www.wetropolis.nl/> there was
demand for a water sensor. As current available sensors were either too
small, or had potential corrosion issues a better design was required.

It needed to be built reproducibly, at scale, cheaply, completely
insulated, have a low energy consumption. The measurements had to be
easy to read on a smartphone.

# <span id="anchor-2"></span><span id="anchor-3"></span>Bill of materials

<img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Two_tubes.jpg"
style="width:4.8811in;height:1.8898in" />

- 19mm copper tape.

- 5/8<sup>th</sup> inner PVC tube.

- 3/4<sup>th</sup> outer PVC tube.

- PCB Board.

- Wires.

- Epoxy glue.

  - Depending on your kit you might need a plastic container and brush
    to apply the epoxy

- black permanent market.

- bucket with water-level.

- Smartphone with Phyphox: <https://phyphox.org/>

- Saw, for cutting the PVC tubes.

- PVC tape or waterproof textile tape to cover the contacts.

# 

# <span id="anchor-4"></span>Phone interface circuit
<img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Phone_Interface_Circuit.jpg" 
style="width:2.35in;height:3.1299in" />

Using an inverter combined with the correct resistors it is possible to
generate a frequency depending on the electrical capacitance between the
two copper strips.

<embed src="Pictures/1008039300007411000052104691352B9E6B14E1.pdf"
style="width:8.2673in;height:5.8453in" />

# <span id="anchor-5"></span>Assembly instructions

<table>
<tbody>
<tr class="odd">
<td>Step</td>
<td>Description</td>
<td>Illustration</td>
</tr>
<tr class="even">
<td>1</td>
<td><p>Cut the PVC tubes to length:<br />
550mm for the outer 3/4<sup>th</sup> PVC tube</p>
<p>600mm for the inner 5/8<sup>th </sup>PVC Tube</p></td>
<td><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Two_tubes.jpg"
style="width:2.35in;height:0.9098in" /></td>
</tr>
<tr class="odd">
<td>2a</td>
<td><p>Cut 2 strips of copper tape of the same length, </p>
<p>advised is 550mm and tape them on the inner PVC tube<br />
(see 2a and 2b for placement)</p></td>
<td><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Tape_electrodes_on_5-8_inch_PVC_tube.jpg"
style="width:2.35in;height:1.3799in" /></td>
</tr>
<tr class="even">
<td>2b</td>
<td><p>fix the two strips on the inner PVC tube</p>
<p>Leave a small 3 mm gap between the 2 strips as illustrated</p></td>
<td><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/3mm_small_Gap.jpg"
style="width:2.35in;height:1.7626in" /></td>
</tr>
<tr class="odd">
<td>2c</td>
<td>If fixed correctly there should be a large gap, approx. 9mm at the
other side</td>
<td><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/9mm_Large_gap.jpg"
style="width:2.35in;height:1.7098in" /></td>
</tr>
<tr class="even">
<td>3</td>
<td>Slide the outer tube over the inner tube leaving in such a way as to
leave the upper part of the copper plate accessible</td>
<td></td>
</tr>
<tr class="odd">
<td>4</td>
<td>Solder the wire to the copper plates</td>
<td><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Solder_wires_to_electrodes.jpg"
style="width:2.35in;height:2.1299in" /></td>
</tr>
<tr class="even">
<td>5</td>
<td>The smaller tube should extend out of the bigger tube at the bottom
of the device:</td>
<td><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Smaller_tube_extents_at_bottom.jpg"
style="width:2.35in;height:2.0402in" /></td>
</tr>
<tr class="odd">
<td>6</td>
<td>Seal top and bottom using epoxy</td>
<td><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Seal_Top_and_Bottom_with_5minutes_Expoxy_glue.jpg"
style="width:2.35in;height:2.4098in" /></td>
</tr>
<tr class="even">
<td>7</td>
<td>Cover the electrodes with tape</td>
<td><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Phone_Interface_Circuit.jpg"
style="width:2.35in;height:3.0701in" /></td>
</tr>
</tbody>
</table>

# 

# <span id="anchor-6"></span><span id="anchor-7"></span>Calibrating

<img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Screenshot_Calibration.png"
style="width:2.35in;height:2.9598in" />

To get correct measurements from the device it needs to be calibrated.

To do this connect the device to a multimeter and take measurements for
different depths.

<img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Ca_0cm.jpg"
style="width:2.2256in;height:1.6693in" /><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Ca_41cm.jpg"
style="width:2.2126in;height:1.6571in" />

## 

## <span id="anchor-8"></span>Example of obtained data-points:

<img src="./ObjectReplacements/Object 1"
style="width:2.5902in;height:3.8917in" />

<img src="./ObjectReplacements/Object 2"
style="width:4.8839in;height:3.0075in" />

## 

## <span id="anchor-9"></span>Depending on the depth different frequencies will be generated

<img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Audio%20spectrum%202020-05-31%2016-53-47.png"
style="width:2.35in;height:5.0902in" /><img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Audio%20spectrum%202020-05-31%2016-54-56.png"
style="width:2.35in;height:5.0902in" />

### <span id="anchor-10"></span>Example results

|            |                                                                  |
|------------|------------------------------------------------------------------|
| 0cm depth  | <img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Audio%20spectrum_0cm_H2O.png" 
              style="width:3.3098in;height:3.8264in" />                         |
| 41cm depth | <img src="https://github.com/kittengineering/Capacitive_Water_Sensor/blob/main/images/Audio%20spectrum_41cm_H2O.png" 
              style="width:3.3098in;height:3.8299in" />                         |

# <span id="anchor-11"></span>Extra information

## <span id="anchor-12"></span>Accessory Specification: 3.5 mm Headset

This article specifies requirements for 3.5 mm plug headsets to function
uniformly across the Android ecosystem.

Device manufacturers should consult the [3.5 mm jack
specification](https://source.android.com/devices/accessories/headset/jack-headset-spec)
and the [Android Compatibility Definition
Document](https://source.android.com/compatibility/android-cdd) (CDD)
for additional requirements.

### <span id="anchor-13"></span><span id="anchor-14"></span>Functions

|                  |                   |
|------------------|-------------------|
| Function         | Accessory Support |
| Stereo Audio Out | Required          |
| Audio in (Mic)   | Required          |
| Ground           | Required          |

### <span id="anchor-14"></span><span id="anchor-15"></span>Control-function mapping

|                  |                   |                                                                                 |
|------------------|-------------------|---------------------------------------------------------------------------------|
| Control Function | Accessory Support | Description                                                                     |
| Function A       | Required          | Play/pause/hook (Short Press), Trigger Assist (Long Press), Next (Double Press) |
| Function B       | Optional          | Vol+                                                                            |
| Function C       | Optional          | Vol-                                                                            |
| Function D       | Optional          | Reserved (Pixel devices use this to launch voice commands)                      |

Assign functions to buttons as follows:

- All one-button headsets must implement Function A.

- Headsets with multiple buttons must implement functions according to
  the following pattern:

  - 2 functions: A and D
  - 3 functions: A, B, C
  - 4 functions: A, B, C, D

### <span id="anchor-16"></span><span id="anchor-17"></span>Mechanical

|                          |                   |                                                           |
|--------------------------|-------------------|-----------------------------------------------------------|
| Function                 | Accessory Support | Notes                                                     |
| 4 conductor 3.5 mm plug  | Required          | Ref: EIAJ-RC5325A standard                                |
| CTIA pinout order (LRGM) | Required          | Except in regions with legal requirements for OMTP pinout |
| OMTP pinout order (LRMG) | Optional          |                                                           |
| Microphone               | Required          | Must not be obstructed when operating headset controls    |

### <span id="anchor-17"></span><span id="anchor-18"></span>Electrical

|                                         |                      |                                                                                                                                                                                   |
|-----------------------------------------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Function                                | Accessory Support    | Description                                                                                                                                                                       |
| Ear speaker impedance                   | 16 ohms or higher    | Recommend 32-300 ohms                                                                                                                                                             |
| Mic DC resistance                       | 1000 ohms or higher  | Mic characteristics must be compliant with section 5.4 **Audio Recording** of the current [Android CDD](https://source.android.com/compatibility/android-cdd#5_4_audio_recording) |
| Control Function Equivalent impedance\* | 0 ohm                | \[Function A\] Play/Pause/Hook                                                                                                                                                    |
| 240 ohm +/- 1% resistance               | \[Function B\]       |                                                                                                                                                                                   |
| 470 ohm +/- 1% resistance               | \[Function C\]       |                                                                                                                                                                                   |
| 135 ohm +/- 1% resistance               | \[Function D\]       |                                                                                                                                                                                   |

**\*Total impedance from positive mic terminal to GND when button is
pressed with 2.2 V mic bias applied through 2.2 kOhm resistor**

In the following diagrams, Button A maps to Function A, Button B to
Function B, and so on.

### 

### <span id="anchor-18"></span><span id="anchor-19"></span>Reference headset test circuits

The following diagram for Reference Headset Test Circuit 1 shows the
CTIA pinout for a 4-segment plug. For the OMTP pinout, switch the
positions of the MIC and GND segments.

<img
src="https://source.android.com/devices/accessories/headset/images/headset-circuit1.png"
title="reference-headset-test-circuit-1"
style="width:5.7709in;height:4.9791in" />

****Figure 1.**** Reference headset test circuit 1

The following diagram for Reference Headset Test Circuit 2 shows how the
actual resistor values (R1 - R4) are altered to meet this specification.

<img
src="https://source.android.com/devices/accessories/headset/images/headset-circuit2.png"
title="reference-headset-test-circuit-2"
style="width:5.7709in;height:3.4272in" />

****Figure 2.**** Reference headset test circuit 2

The actual resistance of the buttons parallel with the microphone
(R1-R4) is based on the microphone capsule resistance (Rmic) and the
equivalent impedance values (ReqA-ReqD). Use the following formula:

**Req*<sub>*N*</sub>*=(R*<sub>*mic*</sub>*\*R*<sub>*n*</sub>*)/(R*<sub>*mic*</sub>*+R*<sub>*n*</sub>*)**

Where R**n** is the actual resistance of a button, Req**N** is the
equivalent impedance value of that button (provided), and Rmic is the
microphone impedance value.

The example above assumes a 5 kohm microphone impedance (Rmic); to
achieve an equivalent R4 impedance of 135 ohm (ReqD), the actual
resistor value (R4) must be 139 ohms.
