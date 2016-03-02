# Create the flash image

## Open the console
```
$>cd liblinkit
$>sudo chmod 777 /dev/ttyACM0 
$>make brd-console
```
## Push the reset button to enter the bootrom xmodem mode

![](https://github.com/ibanezchen/wiki-attachments/blob/master/linkit-rst.png)
The console should probe like that:
```
CCCCC
```
## use xmodem to transmit the loader image, e.g. Ctrl+A, S if you are using the minicom.
## select linklit/bin/loader.bin to transmit and after it boots, it shows a menu like:
```
fota: TMP is empty, skip upgrade                                                
                                                                                
1. up loader(0x0)                                                               
2. up app(0x7c000)                                                              
3. up ncp(0xb000)                                                               
c. boot app                                                                     
w. wait                                  
```
## create the loader image on flash
* select option 1
* issue the xmodem transmission on liblinkit/bin/loader.bin
   
## reboot into the loader mode
* remove the jumper to enter auto-boot mode
![](https://github.com/ibanezchen/wiki-attachments/blob/master/linkit.png)
* press the reset button again 
