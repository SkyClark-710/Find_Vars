#Secure Boot variable binary search

Runninng searches for secure boot and PK variables in SPI/BIOS binary then prints the byte'(s) state. 

0x00 = "ERASED" and if the state byte is not 0x00 it prints “still ACTIVE".
