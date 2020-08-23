### AT+CWDHCP - Enable/Disable DHCP  
    
|Type|Instruction|Response|    
|-----|:-----:|:-----:|     
|Set|AT+CWDHCP=_mode_,_en_|OK|    
 

**Parameter Description**    
_mode_  
0 : set ESP8266 softAP  
1 : set ESP8266 station  
2 : set both softAP and station  

_en_  
0 : Disable DHCP  
1 : Enable DHCP  
(anything other than 0 counts as 1)