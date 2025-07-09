# Nanomodbus library on Embox
NanoMODBUS is a small C library that implements the Modbus protocol. It is especially useful in embedded and resource-constrained systems like microcontrollers. 

You can see source on this page [nanomodbus](https://github.com/debevv/nanoMODBUS)
## Configure 
You should add the following in mods.conf if you want to use it on Embox:

`include third_party.lib.nanomodbus`

## Demo project on Nucleo-F429zi 


The board Nucleo-F429zi was used for demonstration of nanomodbus library operation.

The [code](https://github.com/debevv/nanoMODBUS/tree/master/examples/linux), presented in the library was used as an example.
First of all, a server was developed. It can switch the leds on the board itself (in our case, 3).

The server listens for Modbus requests on port 502 and allows clients to read and write the state of the LEDs using Modbus coil operations.


### Build 

`make confload-project/nanomodbus/nucleo_f429zi_demo && make`

### Nanomodbus on Nucleo-F429zi

After loading Embox on nucleo_f429zi we can see that _nanomodbus_server_ was started: 
```console
Started shell [tish] on device [diag]
loading start script:
> mkdir -s /conf
> mount -t DumbFS /dev/stm32flash0 /conf
> conf_setup
> netmanager
> service httpd /http_admin
Starting service: httpd
Successfully started
> service telnetd
Starting service: telnetd
Successfully started
> partition
> mkdir -s /mnt
> service nanomodbus_server
Starting service: nanomodbus_server
Modbus TCP server started at 0.0.0.0:502
Could not add service (the pool is full)
Successfully started
embox>
```
### TCP Client
First of all, we need clone and make the library on the host.

`git clone https://github.com/debevv/nanoMODBUS nanomodbus`

`cd nanomodbus `

Code for client :

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>
#include <unistd.h>
#include <termios.h>
#include "nanomodbus.h"
#include "examples/linux/platform.h"

void print_menu() {
    printf("\nModbus Light Control Menu:\n");
    printf("Usage: [Led number 1-3] [instruction 1-2]\n"); 
    printf("\nEvalable instructions:\n");
    printf("1. Turn ON light (coil 0)\n");
    printf("2. Turn OFF light (coil 0)\n");
    printf("Choice: ");
}

int main(int argc, char* argv[]) {
    if (argc < 3) {
        fprintf(stderr, "Usage: %s [address] [port]\n", argv[0]);
        fprintf(stderr, "Example: %s 127.0.0.1 1502\n", argv[0]);
        return 1;
    }

    // Set up the TCP connection
    void* conn = connect_tcp(argv[1], argv[2]);
    if (!conn) {
        fprintf(stderr, "Error connecting to server\n");
        return 1;
    }

    nmbs_platform_conf platform_conf;
    nmbs_platform_conf_create(&platform_conf);
    platform_conf.transport = NMBS_TRANSPORT_TCP;
    platform_conf.read = read_fd_linux;
    platform_conf.write = write_fd_linux;
    platform_conf.arg = conn;

    // Create the modbus client
    nmbs_t nmbs;
    nmbs_error err = nmbs_client_create(&nmbs, &platform_conf);
    if (err != NMBS_ERROR_NONE) {
        fprintf(stderr, "Error creating modbus client: %s\n", nmbs_strerror(err));
        disconnect(conn);
        return 1;
    }

    // Set timeout
    nmbs_set_read_timeout(&nmbs, 1000);

    printf("Connected to Modbus server at %s:%s\n", argv[1], argv[2]);
    printf("Controlling light bulb at coil address 0\n");

    bool running = true;
    uint16_t address = 0;  // We'll control coil at address 0
    nmbs_bitfield coils = {0};
    char input[100]; 
    int num1, num2, choice;


    while (running) {
        print_menu();
        if (fgets(input, sizeof(input), stdin) == NULL) {
            printf("Input error.\n");
        }
        if (sscanf(input, "%d %d", &num1, &num2) != 2) {
            printf("Wrong input\n Usage: [Led number 1-3] [instruction 1-2]\n");
        } else {
            address = (uint16_t)(num1 - 1);
            choice = num2; 
        }
        printf("\n");

        switch (choice) {
            case 1:  // Turn ON
                nmbs_bitfield_write(coils, 0, true);
                err = nmbs_write_multiple_coils(&nmbs, address, 1, coils);
                if (err != NMBS_ERROR_NONE) {
                    fprintf(stderr, "Error turning ON light: %s\n", nmbs_strerror(err));
                }
                else {
                    printf("Light turned ON\n");
                }
                break;

            case 2:  // Turn OFF
                nmbs_bitfield_write(coils, 0, false);
                err = nmbs_write_multiple_coils(&nmbs, address, 1, coils);
                if (err != NMBS_ERROR_NONE) {
                    fprintf(stderr, "Error turning OFF light: %s\n", nmbs_strerror(err));
                }
                else {
                    printf("Light turned OFF\n");
                }
                break;

            default:
                printf("Invalid choice. Please try again.\n");
                break;
        }
    }

    // Close connection
    disconnect(conn);
    printf("Disconnected from server\n");
    return 0;
}
```

### Build client
`gcc client_stm32.c nanomodbus.c -o client -I examples/linux/platform.h`

`Usage: ./client [address] [port]`

`./client 192.168.2.128 502`

For starting client we use board ip:
```console
embox>ifconfig
eth0    Link encap:Ethernet  HWaddr aa:bb:cc:dd:ee:02
        inet addr:192.168.2.128  Bcast:192.168.2.255  Mask:255.255.255.0
        inet6 addr: ::/??  Scope:Host
        UP BROADCAST MULTICAST  MTU:1514  Metric:0
        RX packets:0 errors:0 dropped:0 overruns:0 frame:0
        TX packets:28 errors:0 dropped:0 overruns:0 carrier:0
        collisions:0
        RX bytes:0 (0 MiB)  TX bytes:1572 (0 MiB)
        Interrupt:61 Base address:0x40028000

embox>
```

After starting client you can see the following usage:
```console 
(base) user@users-MacBook-Air nanoMODBUS-1.20.1 % ./client 192.168.2.128 502
Connected to Modbus server at 192.168.2.128:502
Controlling light bulb at coil address 0

Modbus Light Control Menu:
Usage: [Led number 0-2] [instruction 1-5]

Evalable instructions:
1. Turn ON light (coil 0)
2. Turn OFF light (coil 0)
Choice:
```

Now you can ON/OFF leds. 
For example, if you want turn on first led write _0 1_, where 0 - led number, 1 - turn On instruction.

[![Watch the video]()](https://drive.google.com/file/d/1MrUl7Xo7Mu_LhbN0Ty4Z614QkL7n5Kbf/view?usp=sharing)






