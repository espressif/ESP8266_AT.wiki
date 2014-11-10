# Compiler

Notice: 
AT compilation is based on the correspondence SDK, we need to copy all files in "at" to folder "app" of sdk to compile.

Get [compiler](http://bbs.espressif.com/viewtopic.php?f=5&t=2) from Espressif BBS.

Get correspondence [SDK](http://bbs.espressif.com/viewforum.php?f=5) from Espressif BBS

## Compilation Steps:
1. Run gen_misc_plus.sh 1 to generate user1.bin at “\esp_iot_sdk\bin\upgrade".
1. Run "make clean" to clean up all previous compilation. 
1. Run "gen_misc_plus.bat user2" to generate user2.bin at "\esp_iot_sdk\bin\upgrade".

## Download:
* boot.bin   0x00000.
* user1.bin  0x01000.
* user2.bin  0x41000.
* esp_init_data_default.bin 0x7C000
* blank.bin  0x7E000
