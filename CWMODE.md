### AT+CWMODE - WIFI mode（station/softAP/station+softAP）
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|  
|Query|AT+CWMODE?|+CWMODE:mode   OK|Query AP’s info which is connect by ESP8266.|   
|Set|AT+CWMODE=_mode_|OK / ERROR|Set AP’s info which will be connect by ESP8266.|   

**Parameter Description**    
_mode_：  
1  means Station mode  
2  means AP mode  
3  means AP + Station mode  