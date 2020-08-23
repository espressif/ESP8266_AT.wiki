### AT+CIPAPMAC - Set mac address of ESP8266 softAP  
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|  
|Query|AT+CIPAPMAC?|+CIPAPMAC:_mac_   OK|Get mac address of ESP8266 softAP.|   
|Set|AT+CIPAPMAC=mac|OK|Set mac of ESP8266 softAP.|   

**Parameter Description**     
_mac_： string - MAC address of ESP8266 softAP.  
  
  
**Example**    
AT+CIPAPMAC="2c:aa:35:97:d4:7b"    