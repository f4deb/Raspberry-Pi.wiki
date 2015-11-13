**1. Using minicom on the UART**

Install minicom:

sudo apt-get install minicom

Running minicom:

minicom -b 115200 -o -D /dev/ttyUSB0

To test the UART is working you can simply link the TX and RX pins to each other and verify minicom receives what you type. 


**2. Troubleshooting UART Problems**

The above code works (we've used it for TX and RX). If you can't get to to work for you and you've been through the steps to release the UART from being used for the console try the following:
Permissions

This command will set read and write access permissions for all users on the UART – it shouldn't be needed but can be used just to be sure there is not a permissions problem:


**sudo chmod a+rw /dev/ttyUSB0**