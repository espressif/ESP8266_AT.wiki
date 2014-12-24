# Compiler

Notice: 
AT compilation is based on the correspondence SDK, we need to copy all files in "at" to folder "app" of sdk to compile.

Get [compiler](http://bbs.espressif.com/viewtopic.php?f=21&t=86) from Espressif BBS.

Get correspondence [SDK](http://bbs.espressif.com/viewforum.php?f=5) from Espressif BBS

## Compilation Steps:
1. Run "gen_misc_plus.sh 1" to generate user1.bin at “\esp_iot_sdk\bin\upgrade".
1. Run "gen_misc_plus.sh 2" to generate user2.bin at "\esp_iot_sdk\bin\upgrade".

## Download:
* boot.bin , downloads to flash  0x00000.
* user1.bin , downloads to flash  0x01000.
* user2.bin , downloads to flash  0x41000.
* esp_init_data_default.bin , downloads to flash 0x7C000
* blank.bin , downloads to flash  0x7E000
