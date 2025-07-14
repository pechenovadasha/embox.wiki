# ISM43362 wifi module 

The B-L475E-IOT01A2 board based on the ISM43362_M3x_l44 module was used for testing.

The demo project is located in the folder project/ism43362_eS_wifi.

### Build

`make confload-project/ism43362_eS_wifi/stm32l4-discovery`

`make`

### Set up wifi module 

Start `embox>ism43362_test` after loading embox on board.

AT commands was used for configuration ISM43362 wifi module. The full list of commands can be found on the IWIN [IWIN "AT Commands" website](https://www.inventeksys.com/iwin/at-cmds/).

### STEP-BY-STEP SETUP:

```bash
1. Configure SSID:
   C1=Your_WiFi_Name`

2. Set password:
   C2=Your_WiFi_Password`

3. Select security (4 for WPA2):
   C3=4`

4. Enable DHCP (1 for ON):
   C4=1`

5. Connect to network:
   C0`

6. Verify connection (should return '1'):
   CS`

TROUBLESHOOTING:
- If connection fails, check:
  1. Correct SSID/password
  2. Matching security type
  3. DHCP settings

EXAMPLE COMPLETE SETUP:
C1=MyHomeWiFi`
C2=SecurePassword123`
C3=4`
C4=1`
C0`
CS`
```

### Test connection 

```Bash
T1=8.8.8.8` (for example google)
T2=3`       (number of attempts)          
T0`
```

```Bash
WiFi module>T1=8.8.8.8`

Total 0 bytes in answer
WiFi module>T2=3`

Total 0 bytes in answer
WiFi module>T0`
8.8.8.8,8
8.8.8.8,6
8.8.8.8,6
8.8.8.8,8
Total 42 bytes in answer
WiFi module>
```