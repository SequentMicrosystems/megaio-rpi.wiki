# MEGAIO 
[MEGA-IO-UsersGuide.pdf](https://github.com/user-attachments/files/24123221/MEGA-IO-UsersGuide.pdf)

Some highlights

Pin 7 is allocated for the interrupt handler, leaving
23 GPIO pins available for the user. MEGA-IO adds the following I/O functions:

Eight on-board relays
Eight 12 bit A/D inputs
Eight optically isolated inputs
One 12 bit DAC Output
Four open collector outputs
Six GPIO's
<img width="488" height="339" alt="layout HA" src="https://github.com/user-attachments/assets/cdf84718-791a-4205-90f5-d11582b25a85" />

<img width="481" height="623" alt="pinout HA" src="https://github.com/user-attachments/assets/f360a84e-440d-4850-8c31-05c6639078e5" />

<img width="531" height="519" alt="relays HA" src="https://github.com/user-attachments/assets/701e4804-d2f8-4d01-994e-7467bcc56d10" />

POWER REQUIREMENTS

The Mega-IO card requires +5V power, supplied either from the Raspberry Pi expansion bus, or from its own 2.1mm power jack. The on-board relays are connected to the +5V. A local 3.3V regulator powers the rest of the circuits.

We recommend using only one +5V source to power both the Raspberry Pi and the Mega-IO card.

Raspberry Pi 3 current consumption: 250 mA @ +5V
Mega-IO current consumption: 60 mA @ +5V (all relays OFF)
Mega-IO currennt consumption: 800 mA @ +5V (all relays ON)

The USB connector which powers the Raspberry Pi can supply maximum 1.5A.

The jack which powers the Mega-IO card can supply 3A. We recommend using this jack and a 5V regulated power supply rated at 2A or higher.

The Mega-IO card can be stacked up to four levels. A multi-stack configuration can be powered from any of the cards. A four stack needs 500 mA for electronic circuits, leaving 2.5A for relays. With some margin of error, not more than 24 relays can be ON at the same time.

In the rare event that your application uses four Mega-IO cards and requires that all relays be ON at the same time, you need a power source that can supply minimum 4A. You also need to split the power cable and feed the +5V through two Mega-IO cards.