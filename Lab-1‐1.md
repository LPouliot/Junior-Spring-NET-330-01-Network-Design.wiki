# Lab 1-1: Simple Network Hardware lab

In class, working in groups, we will build the following

![image](https://github.com/user-attachments/assets/88d9f2af-e7aa-46ff-8f12-8a5ef389c843)

### Equipment:

* 1841 router will be an 1841 router!
* 2960 switches can be small Netgear switches for simplicity
* Laptop/server can be Foster Workstations booted to Kali Linux Thumbdrives 

### Connections:

**Use ethernet cables to connect gear:**
* Use Ethernet ports on the 1841 (and not the Serial ports)


**Console into the 1841 using a USB console cable and Putty:**
* Plug serial console cable (light blue) into USB port on Workstation
* Open Device Manager to see what COM port it is using:
* Connect cable to console port (also light blue) on router
* Power on switch (plug it in if not already running)
* Open Putty on Workstation
* Under Connection - Go to Serial and enter the following:
* Serial Line to Connect: COM port from Step 2
* * Bits per sec    :  9600 
* * Data bits       :     8 
* * Parity          :  none 
* * Stop bits       :     1 
* * Flow control    :  none
* Under Session - Select Serial and change the COM port to the # from Step 2:
* Click Open - Hit Enter and you should have access!

3. Subnet for Foster is 192.168.3.0/24 






