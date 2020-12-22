## MPLAB IPE Settings
1. Enter advanced mode
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Enter%20Advanced%20Mode.jpg)
    * Opperate -> Family: All Families
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/All%20Familys.jpg)
    * Opperate -> Device: PIC18f66k22
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Device.jpg)
    * Opperate -> Tool: "PICkit3 S.No: XXXXXXXXXXX"
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Tool.jpg)
    * Power -> Power Target circuit from PICkit3: CHECKED
    * Power -> Voltage Level: 3.25
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Power%20Settings.jpg)
    * Memory -> Preserve EEPROM Memory: CHECKED
    * Memory -> Leave the rest default
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Memory%20Settings.jpg)
    * Production -> Allow Export Hex: CHECKED
    * Production -> Allow Import Hex file: CHECKED
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Production%20Settings.jpg)

2. Opperate -> Tool -> Connect
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Connect.jpg)
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Successfull%20Connection.jpg)
## Backup Original Firmware
1. Opperate -> READ
2. File -> Export -> HEX
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Export.jpg)

## Flash NeXT Firmware
1. Opperate -> Hex File -> Browse: "SHS3321 - PIC18F66K22 - NeXT.hex"
2. Opperate -> Program
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB/Import%20and%20Program.jpg)