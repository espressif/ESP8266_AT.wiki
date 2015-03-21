### AT+CIPMUX – Enable multiple connections or not  

|Type|Instruction|Response|Function|  
|-----|:------|:-----:|-----|  
|Set|AT+CIPMUX=`mode`|OK|Set connection mode, single connection or multiple connection.  
 
**Parameter description：**  
`mode`:  
 - 0:  single connection  
 - 1:  multiple connection   
  
**NOTE**  
This mode can only be changed after all connections are disconnected. If server is started, reboot is required.