Each instruction maybe contains four types of AT commands.    

|Type|Instruction Format|Description|  
|----------|---------------|-----------------------------------|  
|Test|	AT+CMD=?	|Query the Set command or internal parameters and its range values.  
|Query|	AT+CMD?	|Returns the current value of the parameter.  
|Set|	AT+CMD=Parameter|Set the value of user-defined parameters in commands and run.  
|Execute|	AT+CMD	|Runs commands with no user-defined parameters.  

  
Note:   
1. Not all AT instruction has four commands.  
1. [] = default value, not required or may not appear   
1. String values require double quotation marks, for example:  AT+CWSAP=“ESP756190”,”21030826”,1,4  
1. Baud rate = 115200    
1. AT instruction ends with “\r\n”   
