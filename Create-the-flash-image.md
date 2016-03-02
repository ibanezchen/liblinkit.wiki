# Create the flash image

## Open the console
```
$>cd liblinkit
$>sudo chmod 777 /dev/ttyACM0 
$>make brd-console
```
## Push the reset button 

![](https://github.com/ibanezchen/wiki-attachments/blob/master/linkit-rst.png)
This makes the chip to enter the bootrom xmodem mode, which should probe console like that:
```
CCCCC
```
## Transmit the loader image
* Use the terminal program to transmit with xmodem, e.g. Ctrl+A, S if you are using the minicom.
* select linklit/bin/loader.bin 

## Enter the loader
After the transmission, the loader should boot and shows a menu like:
```
fota: TMP is empty, skip upgrade                                                
                                                                                
1. up loader(0x0)                                                               
2. up app(0x7c000)                                                              
3. up ncp(0xb000)                                                               
c. boot app                                                                     
w. wait                                  
```
## Create the loader image on flash
* select option 1
* issue the xmodem transmission on liblinkit/bin/loader.bin
   
## Reboot into the loader mode
* remove the jumper to enter auto-boot mode
![](https://github.com/ibanezchen/wiki-attachments/blob/master/linkit.png)
* Press the reset button again 
```
fota: TMP is empty, skip upgrade                                                
                                                                                
1. up loader(0x0)                                                               
2. up app(0x7c000)                                                              
3. up ncp(0xb000)                                                               
c. boot app                                                                     
w. wait                                  
```

## Build the application rom image
```
$>cd liblinkit
$>make main.rom
```

## Create the application image
* Press the reset button the enter the loader mode
* Select option 2
* Issue the xmodem transmission on liblinkit/main.rom
* Reboot and the loader will boot the application after polling 3 seconds.
```
1. up loader(0x0)                                                               
2. up app(0x7c000)                                                              
3. up ncp(0xb000)                                                               
c. boot app                                                                     
w. wait                                                                         
  0                                                                             
==c                                                                             
slow 50                                                                         
fast 30                                                                         
slow 50                                                                         
fast 30                                                                         
fast 30                                             
```