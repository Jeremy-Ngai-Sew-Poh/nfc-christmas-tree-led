# NFC Christmas Tree LED PCB

<img src="images/blinking.gif" width="600" alt="blinking demo" />

[![Watch the video](images/lights_on.png)](https://vimeo.com/1257741987)
↑ click to watch demo!

![Front Image](images/front.jpg)

When tapped against a phone, the 13 christmas colored led starts blinking without battery! I made this project to learn abit about RF, looking to improve it too

Uses passive RF harvester with PCB coil and full wave rectifier to power the christmas tree.

## Real World Tests
The light behaviour really depend on your phone transmitter cause there is no NFC tag IC.

* **iPhone (Read Mode):** Continuous blink (Tested on iPhone 15 Pro). 
* **iPhone (Idle):** Blink once when tapped unless moved again (Tested on iPhone 15 Pro).
* **Android (Unlocked, NFC on):** Blinks 4 times when tapped unles moved again (Tested on Honor 600 Pro).

## Repository Structure
* `easyeda`: Contains gerber file and easyeda project.
* `images`: Project images.

## Bill of Material (BOM)
| Component | Variation | Quantity | Link | Price |
| :--- | :--- | :---: | :--- | :---: |
| PCB | 0.8 mm | 1 | - | $2.00 |
| 0603 LED Diode | Dark green | 10 | [aliexpress](https://s.click.aliexpress.com/e/_c3oneF9x) | $1.50 |
| 0603 LED Diode | Red | 2 | [aliexpress](https://s.click.aliexpress.com/e/_c3oneF9x) | $1.50 |
| 0603 LED Diode | Amber | 1 | [aliexpress](https://s.click.aliexpress.com/e/_c3oneF9x) | $1.50 |
| BAT54S Schottky barrier diode | SOT-23 | 2 | [aliexpress](https://s.click.aliexpress.com/e/_c4Lj4oTT) | $1.00 |
| 0805 Capacitor Ceramic | 47pF | 1 | [aliexpress](https://s.click.aliexpress.com/e/_c4q3fT3f) | $0.50 |
| 0805 Capacitor Ceramic | 15pF | 1 | [aliexpress](https://s.click.aliexpress.com/e/_c4q3fT3f) | $0.50 |
| 0805 Capacitor Ceramic | 1uF | 1 | [aliexpress](https://s.click.aliexpress.com/e/_c4q3fT3f) | $0.50 |
| 0805 Resistor | 470 ohm | 13 | [aliexpress](https://s.click.aliexpress.com/e/_c3pTVt5F) | $1.00 |
| **Total** | | | | **$10.00** |

## PCB Layout 
![Schematics](images/schematics.png)
![Front layout](images/front_layout.png)
![Back layout](images/back_layout.png)