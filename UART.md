# Work in Progress!

## Requirements

- SHIFT6mq
- Screwdriver that came with your SHIFT6mq
  - Alternatively any T4 Torx screwdriver should be suitable
- Wires to connect test points
- UART-TTL USB Adapter (I have used [this one](https://www.az-delivery.de/products/usb-ttl-adapter-3-3v-oder-5v-mit-ch340g-und-20cm-jumperkabel))

### Optionally

Depending on whether you want to permanently have wires attached to your 6mq (which makes it less suitable as an actually usable phone) or just a temporary connection, you need:

- Soldering iron
  - And a steady hand!
- Something to temporary hold the wires in place during your UART usage
  - Sorry, i can not really give a lot of guidance here :(

## Removing the case

First of all, properly shutdown your 6mq in case it is powered on!<br>
Next remove the backcover, remove the battery and unscrew all 14 screws securing the housing of the 6mq.

Gently insert your fingernail (or any tool for this purpose) between display and the device frame to loosen their connection and remove the display.

You can also follow [this iFixit guide until Step 5](https://www.ifixit.com/Guide/SHIFT6mq+Display+replacement/139918).

<details>
  <summary>You should end up with the top PCB exposed.</summary>

![remove_top_pcb](https://user-images.githubusercontent.com/2779871/190472575-dc4d8bf7-6a23-4d68-a741-25bb9c31f95d.jpg)
</details>

## Removing the top PCB

Remove the connector (responsible for the POWER and VOLUME buttons) on the right side at the top PCB to expose another screw.<br>
Then remove all 3 screws as shown in the picture.

<details>
  <summary>Click to show picture with marked screw points.</summary>

![remove_top_pcb_screws](https://user-images.githubusercontent.com/2779871/190473950-e599181f-63ae-47de-b6ac-a4403b27b613.jpg)
</details>

<details>
  <summary>Afterwards gently remove the top PCB.</summary>

![top_pcb_removed](https://user-images.githubusercontent.com/2779871/190474739-414ba3e8-8b50-48e6-add5-0db5d2e3d6b8.jpg)
</details>

After you have removed the top PCB, the test points we need are still covered by the SIM card tray.

## Remove SIM card tray from top PCB

TODO: upload video of Micha removing it

## Explanation of test points

<details>
  <summary>After removing the SIM card tray, the test points we need for UART are exposed.</summary>

![top_pcb_testpoints_uncovered](https://user-images.githubusercontent.com/2779871/190476302-4630876b-4a5d-4cf1-ace8-a20cef8841e6.jpg)
</details>

- TH - Thermal test point
- 1.8 (Left and right) - You can connect these two points while booting up to force boot into EDL mode
  - Especially useful if you ever brick the bootloader, as it allows you to unbrick your device using QFIL
- T - Transmit
- R - Receive
- G - Ground

<details>
  <summary>I have soldered the wires and color coded them.</summary>

- TH -> blue
- 1.8 (left) -> green
- 1.8 (right) -> yellow
- T -> orange
- R -> red
- G -> brown

![top_pcb_color_coded](https://user-images.githubusercontent.com/2779871/190477783-04ea0572-b475-4c2f-8fbe-29db3fec020a.jpg)
![top_pcb_color_coded_alternative](https://user-images.githubusercontent.com/2779871/190477794-fafff932-1747-478c-81e2-d706add1ea55.jpg)
</details>

T, R and G are required for UART.

So far i have only used UART for reading logs, therefore i have connected:
- T (orange) of the PCB to RXD of the USB adapter card
- G (brown) of the PCB to GND of the USB adapter card

## Extras for permanent connections

As it was annoying for me to have the device open, i have soldered a whole into the device housing to allow the wires coming through the space for the sim trays.

<details>
  <summary>It looks ugly but it works</summary>

![07_more_room_for_the_sim_tray](https://user-images.githubusercontent.com/2779871/190478867-f9901603-fce7-4022-af35-b514afdfb9ac.jpg)
</details>

When putting the device together again, be sure to carefully connect the fingerprint reader connector again, as this is a bit tricky to connect with all the extra wires connected.

<details>
  <summary>Fingerprint reader connector</summary>

![08_top_pcb_fingerprint_reader](https://user-images.githubusercontent.com/2779871/190479100-56c35b2a-a1de-414c-8821-1073f71e97c6.jpg)
</details>

## Usage of UART

Afterwards just use it :P

For example:
```
sudo minicom -D /dev/ttyUSB0
```