# S-100 Expansion Peripheral Card - Automated Telephone Assistant, 76489 Sound Effect Generators (3), Votrax SC-01 Speech Synthesizer, Real Time Clock and Linear Joysticks (1981)

This repository documents my 1983-1984 era S-100 bus-based "expansion peripheral card" to tie in with my other historial write-ups that make reference to this board. It was my first S-100 card hardware design. Its design is not rocket science but its applications(s) to telephony are most interesting in retrospect.

Telephones handsets were just changing over from rotary dial to touch-tone dialing at the time I started this design project. My primary intent and goal was to design a system that would add DTMF tone dialing capabilities to an existing old-school rotary telephone, and which could act as an "automated telephone answering service" by lifting the handset of the rotary telephone handset through mechanical relays. A Votrax SC-01 would provide computer generated speech synthesis and several SN76489 sound generator chips would provide the necessary telephone "beeps and boops" sound effects. It was one of my many home-brew hardware projects of that era.

<div style="text-align:center">
<img src="/Images/Sorcerer_Peripheral_Board_Aug83-84.webp" alt="" style="width:70%; height:auto;">
</div>

<div style="text-align:center">
<img src="https://github.com/rcl9/Imagery-of-Past-Projects/blob/main/Hardware/1983%20to%201984%20-%20Exidy%20Sorcerer%20S-100%20peripheral%20board.jpg" alt="" style="width:70%; height:auto;">
</div>

## Functionality of the Board

- Circuitry and supporting infrastructure to emulate an "automated telephone answering service"
- Circuitry and signal routing that added DTMF tone dialing to a traditional rotary phone using a Mostek MK5086 tone generator
- Lifting of a rotary phone's handset off its cradle via electronic relays (to get the dial tone)
- Relays, switches, sensors, isolators and LEDs added to a traditional rotary telephone handset to allow control from a computer
- Three SN76489 sound generators (providing 9 voices of music for my forthcoming ALF MC1 music synthesis software clone of 1985)
- A Votrax SC-01 phoeneme speech synthesizer
- A MM58167 real time clock module (early 1980s computers had no RTC)
- Dual linear, potentiometer-based, joysticks based on the February 1979 issue of Kilobaud Magazine ("A joystick interface for your Altair", page 134).
- A 8-bit import/export parallel port based on my "Universal I/O Port" pinouts that I have added to all of my own home-brew computers and peripheral devices built during the 1980s.
- Two Intel 8255 programmable peripheral interface (PPI) chips, with 3 parallel ports per chip

<div style="text-align:center">
<img src="https://github.com/rcl9/Visual-Snapshot-of-my-Exidy-Sorcerer--Purchase-Costs--Purchasing-Criteria/blob/main/Images/Exidy%20Sorcerer%20-%20S100%20internals.webp" alt="" style="width:70%; height:auto;">
</div>

## Schematics

<table style="width:100%">
<tr>
    <th style="width:80%">Function</th>
    <th style="width:20%">Schematic</th>
</tr>

<tr><td>Telephone Auto Dialer</td>
<td><img src="/Schematics/Auto Dialer.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr><td>Telephone Interface</td>
<td><img src="/Schematics/Telephone Interface.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr><td>Input Port 8</td>
<td><img src="/Schematics/Input Port 8.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr><td>Votrax SC-01 Speech Synthesis</td>
<td><img src="/Schematics/Votrax sound chip.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr><td>Sound Effects Generator</td>
<td><img src="/Schematics/Sound effects generator.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr><td>Dual Linear Joysticks</td>
<td><img src="/Schematics/Joysticks.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr>Real Time Clock<td></td>
<td><img src="/Schematics/Real time clock.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr><td>8255 Support - Programmable Peripheral Onterface (PPI)</td>
<td><img src="/Schematics/8255 Support.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr><td>I/O Decode</td>
<td><img src="/Schematics/IO Decode.webp" alt="" style="width:100%; height:auto;"></td></tr>

<tr><td>Buffers</td>
<td><img src="/Schematics/Buffers.webp" alt="" style="width:100%; height:auto;"></td></tr>

</table>
