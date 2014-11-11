### AT+CWLAP - Lists available APs 
  
|Type|Instruction|Response|Function  
|-----|:-----:|:-----:|-----|  
|Set|AT+CWLAP=ssid,mac,ch|+CWLAP:ecn,ssid,rssi,mac OK|Search available APs with specific conditions.  
|execute|AT+CWLAP|+CWLAP:ecn,ssid,rssi,mac  OK|Lists all available APs.  

**Parameter description：**  
ecn:   
 0  OPEN  
 1  WEP  
 2  WPA_PSK  
 3  WPA2_PSK  
 4  WPA_WPA2_PSK  
ssid: string, SSID of AP   
rssi: signal strength   
mac: string, MAC address   