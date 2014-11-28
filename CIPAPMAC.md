### AT+CIPAPMAC - Set mac address of ESP8266 softAP  
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|  
|Query|AT+CIPAPMAC?|+CIPAPMAC:mac   OK|Get mac address of ESP8266 softAP.|   
|Execute|AT+CIPAPMAC=mac|OK|Set mac of ESP8266 softAP.|   

**Parameter Description**     
mac： string, mac address of ESP8266 softAP.  
  
  
**Example**    
AT+CIPAPMAC="2c:aa:35:97:d4:7b"    