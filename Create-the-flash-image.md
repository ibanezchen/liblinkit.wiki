# Create the flash image

* Open the console
```
$>cd liblinkit
$>sudo chmod 777 /dev/ttyACM0 
$>make brd-console
```
* Push the reset button to enter the bootrom xmodem mode

![](https://github.com/ibanezchen/wiki-attachments/blob/master/linkit-rst.png)
```
CCCCC
```
* use xmodem to transmit the loader image, e.g. Ctrl+A, S if you are using the minicom.
* select linklit/bin/loader.bin to transmit
the loader shows a menu like that:
```
fota: TMP is empty, skip upgrade                                                
                                                                                
1. up loader(0x0)                                                               
2. up app(0x7c000)                                                              
3. up ncp(0xb000)                                                               
c. boot app                                                                     
w. wait                                  
```

![](https://github.com/ibanezchen/wiki-attachments/blob/master/linkit.png)