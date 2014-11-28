# AT+GSLP – Enter deep-sleep mode  
  
|Type|Instruction|Response|Parameter|  
|-----|:-----:|:-----:|-----|  
|set|AT+GSLP=time|time OK| time : ms , set the sleep time of ESP8266 in ms.   
  
ESP8266 will wake up after X ms in deep-sleep.  
  
NOTE:  
Hardware has to support deep-sleep wake up (XPD_DCDC connects to EXT_RSTB with 0R).  
