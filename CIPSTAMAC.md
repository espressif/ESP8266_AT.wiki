### AT+CIPSTAMAC - Set mac address of ESP8266 station
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|  
|Query|AT+CIPSTAMAC?|+CIPSTAMAC:mac   OK|Query mac info of ESP8266 station.|   
|Execute|AT+CIPSTAMAC=mac|OK|Set mac of ESP8266 station.|   

**Parameter Description**     
mac： string,mac info of ESP8266 station.  
  

**Example**    
AT+CIPSTAMAC="18:aa:35:97:d4:7b"  