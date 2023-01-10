# []{#anchor}[]{#anchor-1}Introduction

During the Wetropolis project <https://www.wetropolis.nl/> there was
demand for a water sensor. As current available sensors were either too
small, or had potential corrosion issues a better design was required.

It needed to be built reproducibly, at scale, cheaply, completely
insulated, have a low energy consumption. The measurements had to be
easy to read on a smartphone.

# []{#anchor-2}[]{#anchor-3}Bill of materials

![](Pictures/10000000000003AA00000172B5CF27CA9BFA3F23.jpg){width="4.8811in"
height="1.8898in"}

-   19mm copper tape.

-   5/8^th^ inner PVC tube.

-   3/4^th^ outer PVC tube.

-   PCB Board.

-   Wires.

-   Epoxy glue.

    -   Depending on your kit you might need a plastic container and
        brush to apply the epoxy

-   black permanent market.

-   bucket with water-level.

-   Smartphone with Phyphox: <https://phyphox.org/>

-   Saw, for cutting the PVC tubes.

-   PVC tape or waterproof textile tape to cover the contacts.

# 

# []{#anchor-4}Phone interface circuit![](Pictures/10000000000006C0000009001384C25165278EFA.jpg){width="2.35in" height="3.1299in"}

Using an inverter combined with the correct resistors it is possible to
generate a frequency depending on the electrical capacitance between the
two copper strips.

![](Pictures/1008039300007411000052104691352B9E6B14E1.pdf){width="8.2673in"
height="5.8453in"}

# []{#anchor-5}Assembly instructions

+------+------------------------------+------------------------------+
| Step | Description                  | Illustration                 |
+------+------------------------------+------------------------------+
| 1    | Cut the PVC tubes to         | ![](Pictures/1000            |
|      | length:\                     | 0000000003AA00000172B5CF27CA |
|      | 550mm for the outer 3/4^th^  | 9BFA3F23.jpg){width="2.35in" |
|      | PVC tube                     | height="0.9098in"}           |
|      |                              |                              |
|      | 600mm for the inner          |                              |
|      | 5/8^th\ ^PVC Tube            |                              |
+------+------------------------------+------------------------------+
| 2a   | Cut 2 strips of copper tape  | ![](Pictures/1000            |
|      | of the same length,          | 00000000055C00000335425802F8 |
|      |                              | 3D46CD88.jpg){width="2.35in" |
|      | advised is 550mm and tape    | height="1.3799in"}           |
|      | them on the inner PVC tube\  |                              |
|      | (see 2a and 2b for           |                              |
|      | placement)                   |                              |
+------+------------------------------+------------------------------+
| 2b   | fix the two strips on the    | ![](Pictures/1000            |
|      | inner PVC tube               | 0000000003200000025870FD12B1 |
|      |                              | 48244A3F.jpg){width="2.35in" |
|      | Leave a small 3 mm gap       | height="1.7626in"}           |
|      | between the 2 strips as      |                              |
|      | illustrated                  |                              |
+------+------------------------------+------------------------------+
| 2c   | If fixed correctly there     | ![](Pictures/1000            |
|      | should be a large gap,       | 000000000320000002588194BD80 |
|      | approx. 9mm at the other     | BE695AF3.jpg){width="2.35in" |
|      | side                         | height="1.7098in"}           |
+------+------------------------------+------------------------------+
| 3    | Slide the outer tube over    |                              |
|      | the inner tube leaving in    |                              |
|      | such a way as to leave the   |                              |
|      | upper part of the copper     |                              |
|      | plate accessible             |                              |
+------+------------------------------+------------------------------+
| 4    | Solder the wire to the       | ![](Pictures/1000            |
|      | copper plates                | 0000000003F2000003A448BAD278 |
|      |                              | FE0FB071.jpg){width="2.35in" |
|      |                              | height="2.1299in"}           |
+------+------------------------------+------------------------------+
| 5    | The smaller tube should      | ![](Pictures/1000            |
|      | extend out of the bigger     | 0000000002D90000028423DC6903 |
|      | tube at the bottom of the    | DC88531E.jpg){width="2.35in" |
|      | device:                      | height="2.0402in"}           |
+------+------------------------------+------------------------------+
| 6    | Seal top and bottom using    | ![](Pictures/1000            |
|      | epoxy                        | 00000000043E0000046E425E3CED |
|      |                              | 9840794D.jpg){width="2.35in" |
|      |                              | height="2.4098in"}           |
+------+------------------------------+------------------------------+
| 7    | Cover the electrodes with    | ![](Pictures/1000            |
|      | tape                         | 0000000006C000000900A91C15A9 |
|      |                              | 9A7F7E18.jpg){width="2.35in" |
|      |                              | height="3.0701in"}           |
+------+------------------------------+------------------------------+

# 

# []{#anchor-6}[]{#anchor-7}Calibrating![](Pictures/10000001000002D900000398085331E97EDDDADE.png){width="2.35in" height="2.9598in"}

To get correct measurements from the device it needs to be calibrated.

To do this connect the device to a multimeter and take measurements for
different depths.

![](Pictures/1000000000000900000006C0FF156131086798C5.jpg){width="2.2256in"
height="1.6693in"}![](Pictures/1000000000000900000006C056142F487F5D8817.jpg){width="2.2126in"
height="1.6571in"}

## 

## []{#anchor-8}Example of obtained data-points:

![](./ObjectReplacements/Object 1){width="2.5902in" height="3.8917in"}

![](./ObjectReplacements/Object 2){width="4.8839in" height="3.0075in"}

## 

## []{#anchor-9}Depending on the depth different frequencies will be generated

![](Pictures/100000000000043800000924771F16E87D7685C9.png){width="2.35in"
height="5.0902in"}![](Pictures/1000000000000438000009243856D4FD9D9ED798.png){width="2.35in"
height="5.0902in"}

### []{#anchor-10}Example results

  ------------ ------------------------------------------------------------------------------------------------
  0cm depth    ![](Pictures/100000000000042D000004D40A6895F8D37191A9.png){width="3.3098in" height="3.8264in"}
  41cm depth   ![](Pictures/1000000000000433000004DCBF072CB6A5BF5EA0.png){width="3.3098in" height="3.8299in"}
  ------------ ------------------------------------------------------------------------------------------------

# []{#anchor-11}Extra information

## []{#anchor-12}Accessory Specification: 3.5 mm Headset

This article specifies requirements for 3.5 mm plug headsets to function
uniformly across the Android ecosystem.

Device manufacturers should consult the [3.5 mm jack
specification](https://source.android.com/devices/accessories/headset/jack-headset-spec)
and the [Android Compatibility Definition
Document](https://source.android.com/compatibility/android-cdd) (CDD)
for additional requirements.

### []{#anchor-13}[]{#anchor-14}Functions

  ------------------ -------------------
  Function           Accessory Support
  Stereo Audio Out   Required
  Audio in (Mic)     Required
  Ground             Required
  ------------------ -------------------

### []{#anchor-14}[]{#anchor-15}Control-function mapping

  ------------------ ------------------- ---------------------------------------------------------------------------------
  Control Function   Accessory Support   Description
  Function A         Required            Play/pause/hook (Short Press), Trigger Assist (Long Press), Next (Double Press)
  Function B         Optional            Vol+
  Function C         Optional            Vol-
  Function D         Optional            Reserved (Pixel devices use this to launch voice commands)
  ------------------ ------------------- ---------------------------------------------------------------------------------

Assign functions to buttons as follows:

-   All one-button headsets must implement Function A.

-   Headsets with multiple buttons must implement functions according to
    the following pattern:

    -   2 functions: A and D
    -   3 functions: A, B, C
    -   4 functions: A, B, C, D

### []{#anchor-16}[]{#anchor-17}Mechanical

  -------------------------- ------------------- -----------------------------------------------------------
  Function                   Accessory Support   Notes
  4 conductor 3.5 mm plug    Required            Ref: EIAJ-RC5325A standard
  CTIA pinout order (LRGM)   Required            Except in regions with legal requirements for OMTP pinout
  OMTP pinout order (LRMG)   Optional            
  Microphone                 Required            Must not be obstructed when operating headset controls
  -------------------------- ------------------- -----------------------------------------------------------

### []{#anchor-17}[]{#anchor-18}Electrical

  ----------------------------------------- ---------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Function                                  Accessory Support      Description
  Ear speaker impedance                     16 ohms or higher      Recommend 32-300 ohms
  Mic DC resistance                         1000 ohms or higher    Mic characteristics must be compliant with section 5.4 **Audio Recording** of the current [Android CDD](https://source.android.com/compatibility/android-cdd#5_4_audio_recording)
  Control Function Equivalent impedance\*   0 ohm                  \[Function A\] Play/Pause/Hook
  240 ohm +/- 1% resistance                 \[Function B\]         
  470 ohm +/- 1% resistance                 \[Function C\]         
  135 ohm +/- 1% resistance                 \[Function D\]         
  ----------------------------------------- ---------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**\*Total impedance from positive mic terminal to GND when button is
pressed with 2.2 V mic bias applied through 2.2 kOhm resistor**

In the following diagrams, Button A maps to Function A, Button B to
Function B, and so on.

### 

### []{#anchor-18}[]{#anchor-19}Reference headset test circuits

The following diagram for Reference Headset Test Circuit 1 shows the
CTIA pinout for a 4-segment plug. For the OMTP pinout, switch the
positions of the MIC and GND segments.

![](https://source.android.com/devices/accessories/headset/images/headset-circuit1.png "reference-headset-test-circuit-1"){width="5.7709in"
height="4.9791in"}

****Figure 1.**** Reference headset test circuit 1

The following diagram for Reference Headset Test Circuit 2 shows how the
actual resistor values (R1 - R4) are altered to meet this specification.

![](https://source.android.com/devices/accessories/headset/images/headset-circuit2.png "reference-headset-test-circuit-2"){width="5.7709in"
height="3.4272in"}

****Figure 2.**** Reference headset test circuit 2

The actual resistance of the buttons parallel with the microphone
(R1-R4) is based on the microphone capsule resistance (Rmic) and the
equivalent impedance values (ReqA-ReqD). Use the following formula:

**Req*~*N*~*=(R*~*mic*~*\*R*~*n*~*)/(R*~*mic*~*+R*~*n*~*)**

Where R**n** is the actual resistance of a button, Req**N** is the
equivalent impedance value of that button (provided), and Rmic is the
microphone impedance value.

The example above assumes a 5 kohm microphone impedance (Rmic); to
achieve an equivalent R4 impedance of 135 ohm (ReqD), the actual
resistor value (R4) must be 139 ohms.

![](Pictures/100000010000072100000A0D1C9184DC098525A8.png){width="8.3563in"
height="11.7126in"}
