### AT+CIPCLOSE – Close TCP or UDP connection   

|Type|Instruction|Response|Function|  
|-----|:------|:-----:|-----|  
|Set|AT+CIPCLOSE=`id`|OK|Close TCP or UDP connection.For multiply connection mode    
|execute|AT+CIPCLOSE|OK|Close TCP or UDP connection.For single connection mode  

**Parameter description：**  
`id`： ID no. of connection to close, when id=5, all connections will be closed.  
 (In server mode, id=5 has no effect)  
