# REACT: Battery-Swapping Station Electronics

Electronics for a battery-swapping station and the converted electric tuk-tuks it serves. Developed at **Alta Vision** for **REACT** (Renewable Energy Access for the Conversion of Tuk-Tuks), an Innovate UK Energy Catalyst project with the University of Sri Jayewardenepura, the University of Surrey and Large Minority Ltd.

<p align="center">
  <img src="docs/images/master_board_rev002.jpg" height="340" alt="Assembled station master board">
  &nbsp;&nbsp;
  <img src="docs/images/slot_controller_rev002.jpg" height="340" alt="Assembled battery-slot controller board">
  <br><sub>Assembled boards. Left: station master board. Right: battery-slot controller.</sub>
</p>

<p align="center">
  <img src="docs/images/master_board_3d.png" height="300" alt="3D view of the station master board">
  &nbsp;&nbsp;
  <img src="docs/images/slot_board_3d.png" height="300" alt="3D view of the battery-slot controller board">
  <br><sub>3D views. Left: station master board (150 × 105 mm). Right: battery-slot controller (90 × 90 mm).</sub>
</p>

## The charging station

The station stores and charges swappable 24-cell LFP battery packs for electric tuk-tuks. It uses two kinds of board: a master controller that runs the station and connects it to the cloud over 4G, and one controller per battery slot that manages that slot's battery and charger over CAN. This modular split lets the station scale slot by slot.

## My work

- **Station master board:** designed the 4-layer controller board, covering power supplies, LTE connectivity, RS-485 networking, local storage and driver outputs for the station hardware.
- **Battery-slot controller board:** completed the 4-layer per-slot board, which a colleague started: CAN interfaces to the battery's BMS and charger, plus contactor, lock and indicator outputs. Both boards were released with full manufacturing outputs, then fabricated and assembled.
- **Charger-control firmware:** C firmware that lets the slot board act as the battery's BMS on the charger's CAN bus. It identifies the connected charger, sends safe set-points and stops on faults. Prototyped on a Wi-Fi microcontroller, then ported to the slot board.
- **Electric tuk-tuk integration:** integrated and calibrated the vehicle control unit over CAN, analysed road-test logs and diagnosed a telematics fault; wrote a Python tool that verifies firmware updates from CAN captures.

## Tools

Altium Designer · embedded C · CAN analyser and logger · Python
