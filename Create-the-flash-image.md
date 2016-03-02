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
## transmit the loader image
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
   
## reboot into the loader mode
* remove the jumper to enter auto-boot mode
![](https://github.com/ibanezchen/wiki-attachments/blob/master/linkit.png)
* press the reset button again 
```
fota: TMP is empty, skip upgrade                                                
                                                                                
1. up loader(0x0)                                                               
2. up app(0x7c000)                                                              
3. up ncp(0xb000)                                                               
c. boot app                                                                     
w. wait                                  
```