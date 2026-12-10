# WombCare: Home Fetal Wellness Monitor
 
Silicon Labs × FPT IoT Challenge 2026 (Smart Healthcare and Edge AI), Team SilicoVegas, team of four.
 
Full team codebase (firmware, ML pipeline, Android app): https://github.com/U-Phorian/icc-26-WombCare-Silicovegas
 
## Why we built it
 
Fetal distress usually develops over hours, but hospital CTG only watches a pregnancy for 20 to 40 minutes a few times per trimester. Between visits, mothers rely on kick counting, which is inconsistent. WombCare is a belt worn monitor that runs continuously at home and turns each minute of signal into a short wellness reading (Normal, Suspect or Pathologic) that the mother and, if she chooses, her doctor can see.
 
## How it works
 
- **Sensing:** two AD8232 ECG front ends (maternal and abdominal), a PVDF film with an LM358 amplifier for fetal kicks, and an ICM-40627 IMU for maternal motion. The three analogue channels are sampled at 250 Hz each.
- **Processing on the chip (EFR32MG26, Cortex-M33):** a 32 tap normalised LMS filter uses the maternal channel to cancel the mother's heartbeat from the abdominal trace, leaving the fetal ECG. Eight CTG features are extracted every 60 seconds and classified by an int8 model running on TensorFlow Lite Micro.
- **Output:** one 15 byte BLE notification per minute, about 6,000 times less data than the raw signal, so no waveform ever leaves the device.
 
## My contribution: carrier PCB and enclosure
 
I designed the custom PCB that connects the sensor modules to the EFR32MG26 dev kit, and the 3D printed enclosure that houses the device.
 
**PCB**
- J1: EFR32MG26 dev kit header, supplying a shared 3.3 V rail and analogue ground
- J4, J5: two AD8232 modules. Maternal ECG routed to AIN2 (EXP9), fetal ECG to AIN3 (EXP7)
- J2, J3: PVDF kick sensor through the LM358 module, routed to PB07 (EXP3)
- Shared ground plane under the analogue section
 
**Enclosure**
- 3D printed box sized around the board and modules, with openings for connectors and cables
 
![PCB layout](pcb_layout.png)
![Enclosure](enclosure.png)
 
## Files
 
- `pcb/` design files and Gerbers
- `enclosure/` CAD and STL files
- `pcb_layout.png`, `enclosure.png` board layout and enclosure render
 
## Team
 
| Member | Role |
|---|---|
| Jishu Mapdar (lead) | Architecture, BLE, hardware, integration |
| Nitish Dwivedi | Signal processing, TinyML, app |
| Nikolaos Mitsokapas | PCB, 3D enclosure |
| Malay Roy | Architecture, firmware, verification |
