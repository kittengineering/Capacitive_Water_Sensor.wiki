<div style="text-align:center;">Capacitive moist water-level sensor
</div>

<div style="text-align:center;">A DYI sensor for measuring water levels.</div>

<div style="text-align:center;"></div>__NOTOC__
== <div style="text-align:center;">'''''Index'''''</div> ==

[[#RefHeadingToc10874022825771|1 Introduction]]

[[#RefHeadingToc10894022825771|2 Bill of materials]]

[[#RefHeadingToc12324022825771|3 Phone interface circuit]]

[[#RefHeadingToc10914022825771|4 Assembly instructions]]

[[#RefHeadingToc10934022825771|5 Calibrating]]

:[[#RefHeadingToc12344022825771|5.2 Example of obtained data-points:]]

:[[#RefHeadingToc14394022825771|5.3 Depending on the depth different frequencies will be generated]]

::[[#RefHeadingToc14414022825771|5.3.1 Example results]]

[[#RefHeadingToc11604022825771|6 Extra information]]

:[[#RefHeadingToc11624022825771|6.1 Accessory Specification: 3.5 mm Headset]]

::[[#RefHeadingToc11644022825771|6.1.1 Functions]]

::[[#RefHeadingToc14664022825771|6.1.2 Control-function mapping]]

::[[#RefHeadingToc11664022825771|6.1.3 Mechanical]]

::[[#RefHeadingToc11684022825771|6.1.4 Electrical]]

::[[#RefHeadingToc11704022825771|6.1.5 Reference headset test circuits]]


= {{anchor|Toc96944303}} {{anchor|RefHeadingToc10874022825771}} Introduction =

During the Wetropolis project [https://www.wetropolis.nl/ https://www.wetropolis.nl/] there was demand for a water sensor. As current available sensors were either too small, or had potential corrosion issues a better design was required. 

It needed to be built reproducibly, at scale, cheaply, completely insulated, have a low energy consumption. The measurements had to be easy to read on a smartphone.


<div style="color:#c00000;"></div>

= {{anchor|RefHeadingToc10894022825771}} {{anchor|Toc96944306}} Bill of materials =

{{clear}}
[[Image:Image1.png|center]]* 19mm copper tape.
* 5/8<sup>th</sup> inner PVC tube.
* 3/4<sup>th</sup> outer PVC tube.
* PCB Board.
* Wires.
* Epoxy glue.
** Depending on your kit you might need a plastic container and brush to apply the epoxy
* black permanent market.
* bucket with water-level.
* Smartphone with Phyphox: [https://phyphox.org/ https://phyphox.org/]
* Saw, for cutting the PVC tubes.
* PVC tape or waterproof textile tape to cover the contacts.


= {{anchor|RefHeadingToc12324022825771}} Phone interface circuit[[Image:Image12.png]] =

Using an inverter combined with the correct resistors it is possible to generate a frequency depending on the electrical capacitance between the two copper strips.


{{clear}}
[[Image:Image11.png|none]]

= {{anchor|RefHeadingToc10914022825771}} Assembly instructions =

{| align="center" style="border-spacing:0;width:6.7722in;"
|-
| align=center style="border-top:0.5pt solid #000000;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | Step
| align=center style="border-top:0.5pt solid #000000;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | Description
| align=center style="border:0.5pt solid #000000;padding:0.0382in;" | Illustration
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 1
| style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | Cut the PVC tubes to length:550mm for the outer 3/4<sup>th</sup> PVC tube

600mm for the inner 5/8<sup>th </sup>PVC Tube
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | [[Image:Image3.png]]
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 2a
| style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | Cut 2 strips of copper tape of the same length, 

advised is 550mm and tape them on the inner PVC tube(see 2a and 2b for placement)
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | [[Image:Image7.png]]
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 2b
| style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | fix the two strips on the inner PVC tube

Leave a small 3 mm gap between the 2 strips as illustrated
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | {{clear}}
[[Image:Image6.png|center]]
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 2c
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | If fixed correctly there should be a large gap, approx. 9mm at the other side
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | {{clear}}
[[Image:Image4.png|center]]
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 3
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | Slide the outer tube over the inner tube leaving in such a way as to leave the upper part of the copper plate accessible
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | 
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 4
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | Solder the wire to the copper plates
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | [[Image:Image5.png|top]]
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 5
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | The smaller tube should extend out of the bigger tube at the bottom of the device:
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | [[Image:Image8.png|top]]
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 6
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | Seal top and bottom using epoxy
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | [[Image:Image9.png|top]]
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 7
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | Cover the electrodes with tape
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | [[Image:Image10.png|top]]
|-
|}


= {{anchor|RefHeadingToc10934022825771}} {{anchor|Toc96944308}} Calibrating[[Image:Image2.png]] =

To get correct measurements from the device it needs to be calibrated. 

To do this connect the device to a multimeter and take measurements for different depths.

[[Image:Image13.png]][[Image:Image14.png]]


== {{anchor|RefHeadingToc12344022825771}} Example of obtained data-points: ==

[[Image:Object1.png]]

[[Image:Object2.png]]


== {{anchor|RefHeadingToc14394022825771}} Depending on the depth different frequencies will be generated ==

[[Image:Image15.png]][[Image:Image16.png]]


=== {{anchor|RefHeadingToc14414022825771}} Example results ===


{| style="border-spacing:0;margin:auto;width:6.7722in;"
|-
| align=center style="border-top:0.5pt solid #000000;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 0cm depth
| style="border:0.5pt solid #000000;padding:0.0382in;" | [[Image:Image17.png]]
|-
| align=center style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:none;padding:0.0382in;" | 41cm depth
| style="border-top:none;border-bottom:0.5pt solid #000000;border-left:0.5pt solid #000000;border-right:0.5pt solid #000000;padding:0.0382in;" | [[Image:Image18.png|top]]
|-
|}


= {{anchor|RefHeadingToc11604022825771}} Extra information =

== {{anchor|RefHeadingToc11624022825771}} Accessory Specification: 3.5 mm Headset ==



This article specifies requirements for 3.5 mm plug headsets to function uniformly across the Android ecosystem.

Device manufacturers should consult the [https://source.android.com/devices/accessories/headset/jack-headset-spec 3.5 mm jack specification] and the [https://source.android.com/compatibility/android-cdd Android Compatibility Definition Document] (CDD) for additional requirements.

=== {{anchor|RefHeadingToc11644022825771}} Functions ===


{| style="border-spacing:0;width:2.6736in;"
|- style="border:none;padding:0.0194in;"
|| '''Function'''
|| '''Accessory Support'''
|- style="border:none;padding:0.0194in;"
|| Stereo Audio Out
|| Required
|- style="border:none;padding:0.0194in;"
|| Audio in (Mic)
|| Required
|- style="border:none;padding:0.0194in;"
|| Ground
|| Required


|-
|}
=== {{anchor|RefHeadingToc14664022825771}} Control-function mapping ===


{| style="border-spacing:0;width:6.6931in;"
|- style="border:none;padding:0.0194in;"
|| '''Control Function'''
|| '''Accessory Support'''
|| '''Description'''
|- style="border:none;padding:0.0194in;"
|| Function A
|| Required
|| Play/pause/hook (Short Press), Trigger Assist (Long Press), Next (Double Press)
|- style="border:none;padding:0.0194in;"
|| Function B
|| Optional
|| Vol+
|- style="border:none;padding:0.0194in;"
|| Function C
|| Optional
|| Vol-
|- style="border:none;padding:0.0194in;"
|| Function D
|| Optional
|| Reserved (Pixel devices use this to launch voice commands) 
|-
|}
Assign functions to buttons as follows:* All one-button headsets must implement Function A. 
* Headsets with multiple buttons must implement functions according to the following pattern: 
** 2 functions: A and D 
** 3 functions: A, B, C 
** 4 functions: A, B, C, D 



=== {{anchor|RefHeadingToc11664022825771}} Mechanical ===


{| style="border-spacing:0;width:6.6931in;"
|- style="border:none;padding:0.0194in;"
|| '''Function'''
|| '''Accessory Support'''
|| '''Notes'''
|- style="border:none;padding:0.0194in;"
|| 4 conductor 3.5 mm plug
|| Required
|| Ref: EIAJ-RC5325A standard
|- style="border:none;padding:0.0194in;"
|| CTIA pinout order (LRGM)
|| Required
|| Except in regions with legal requirements for OMTP pinout
|- style="border:none;padding:0.0194in;"
|| OMTP pinout order (LRMG)
|| Optional
|| 
|- style="border:none;padding:0.0194in;"
|| Microphone
|| Required
|| Must not be obstructed when operating headset controls


|-
|}
=== {{anchor|RefHeadingToc11684022825771}} Electrical ===


{| style="border-spacing:0;width:6.6931in;"
|- style="border:none;padding:0.0194in;"
|| '''Function'''
|| '''Accessory Support'''
|| '''Description'''
|- style="border:none;padding:0.0194in;"
|| Ear speaker impedance
|| 16 ohms or higher
|| Recommend 32-300 ohms
|- style="border:none;padding:0.0194in;"
|| Mic DC resistance
|| 1000 ohms or higher 
|| Mic characteristics must be compliant with section 5.4 ''Audio Recording'' of the current [https://source.android.com/compatibility/android-cdd#5_4_audio_recording Android CDD]
|- style="border:none;padding:0.0194in;"
|| Control Function Equivalent impedance*
|| 0 ohm
|| [Function A] Play/Pause/Hook
|- style="border:none;padding:0.0194in;"
|| 240 ohm +/- 1% resistance
|| [Function B]
|- style="border:none;padding:0.0194in;"
|| 470 ohm +/- 1% resistance
|| [Function C]
|- style="border:none;padding:0.0194in;"
|| 135 ohm +/- 1% resistance
|| [Function D]
|-
|}
''<nowiki>*Total impedance from positive mic terminal to GND when button is pressed with 2.2 V mic bias applied through 2.2 kOhm resistor</nowiki>''

In the following diagrams, Button A maps to Function A, Button B to Function B, and so on.

=== {{anchor|RefHeadingToc11704022825771}} Reference headset test circuits ===

The following diagram for Reference Headset Test Circuit 1 shows the CTIA pinout for a 4-segment plug. For the OMTP pinout, switch the positions of the MIC and GND segments.

[[Image:headset-circuit1.pnggraphics1.png|top|alt="Reference Headset Test Circuit 1"]]

'''Figure 1.''' Reference headset test circuit 1


The following diagram for Reference Headset Test Circuit 2 shows how the actual resistor values (R1 - R4) are altered to meet this specification.

[[Image:headset-circuit2.pnggraphics2.png|top|alt="Reference Headset Test Circuit 2"]]

'''Figure 2.''' Reference headset test circuit 2

The actual resistance of the buttons parallel with the microphone (R1-R4) is based on the microphone capsule resistance (Rmic) and the equivalent impedance values (ReqA-ReqD). Use the following formula:

''ReqN<nowiki>=(R</nowiki>mic<nowiki>*R</nowiki>n)/(Rmic+Rn)''

Where R''n'' is the actual resistance of a button, Req''N'' is the equivalent impedance value of that button (provided), and Rmic is the microphone impedance value.

The example above assumes a 5 kohm microphone impedance (Rmic); to achieve an equivalent R4 impedance of 135 ohm (ReqD), the actual resistor value (R4) must be 139 ohms.

[[Image:Afbeelding 2.png]]