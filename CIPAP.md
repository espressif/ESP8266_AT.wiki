### AT+CIPAP - Set ip address of ESP8266 softAP   
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|  
|Query|AT+CIPAP?|+CIPAP:ip   OK|Get ip address of ESP8266 softAP.|   
|Execute|AT+CIPAP=ip|OK|Set ip addr of ESP8266 softAP.|   

**Parameter Description**     
ip： string, ip address of ESP8266 softAP.  
  
   
**Example**     
AT+CIPAP="192.168.5.1"     