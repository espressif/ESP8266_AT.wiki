### AT+CIPSERVER – Configure as server   

|Type|Instruction|Response|Function|  
|-----|:------|:-----:|-----|  
|Set|AT+CIPSERVER=`mode`[,`port`]|OK|Configure ESP8266 as server   

**Parameter description：**  
 - `mode`:  
  - 0:  Delete server (need to follow by restart)  
  - 1:	Create server  
 - `port`: port number, default is 333  
  
**NOTE**  
1. Server can only be created when AT+[CIPMUX](CIPMUX)=1  
2. Server monitor will automatically be created when Server is created.  
3. When a client is connected to the server, it will take up one connection，and be provided an ID  
