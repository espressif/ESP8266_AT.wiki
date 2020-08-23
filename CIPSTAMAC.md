### AT+CIPSTAMAC - Set mac address of ESP8266 station
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|  
|Query|AT+CIPSTAMAC?|+CIPSTAMAC:_mac_   OK|Query mac info of ESP8266 station.|   
|Set|AT+CIPSTAMAC=mac|OK|Set mac of ESP8266 station.|   

**Parameter Description**     
_mac_： string - MAC of ESP8266 station.  
  

**Example**    
AT+CIPSTAMAC="18:aa:35:97:d4:7b"  