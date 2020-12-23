## MPLAB IPE Settings
1. Enter advanced mode
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Enter%20Advanced%20Mode.jpg)
    * Opperate -> Family: All Families
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/All%20Familys.jpg)
    * Opperate -> Device: PIC18f66k22
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Device.jpg)
    * Opperate -> Tool: "PICkit3 S.No: XXXXXXXXXXX"
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Tool.jpg)
    * Power -> Power Target circuit from PICkit3: CHECKED
    * Power -> Voltage Level: 3.25
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Power%20Settings.jpg)
    * Memory -> Preserve EEPROM Memory: CHECKED
    * Memory -> Leave the rest default
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Memory%20Settings.jpg)
    * Production -> Allow Export Hex: CHECKED
    * Production -> Allow Import Hex file: CHECKED
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Production%20Settings.jpg)

2. Opperate -> Tool -> Connect
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Connect.jpg)
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Successfull%20Connection.jpg)
## Backup Original Firmware
1. Operate -> READ
2. File -> Export -> HEX
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Export.jpg)

## Flash NeXT Firmware
1. Opperate -> Hex File -> Browse: "SHS3321 - PIC18F66K22 - NeXT.hex"
2. Opperate -> Program
![](https://raw.githubusercontent.com/pingu2211/SHS3321-NexT-Firmware/main/MPLAB-Screenshots/Import%20and%20Program.jpg)