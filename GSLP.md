# AT+GSLP – Enter deep-sleep mode  
  
|Type|Instruction|Response|Parameter|  
|-----|:-----:|:-----:|-----|  
|Set|AT+GSLP=_time_|OK| time : ms , set the sleep time of ESP8266 in ms.   
  
ESP8266 will wake up after _time_ ms in deep-sleep.  
  
NOTE:  
Hardware has to support deep-sleep wake up (XPD_DCDC connects to EXT_RSTB with 0R).  
