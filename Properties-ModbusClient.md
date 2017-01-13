<b>.NET Properties (.DLL)</b>
<b>bool Connected</b><br>
returns "TRUE" if client is connected to Server and "FALSE" if not

<b>string IPAddress</b><br>
gets or sets the IP-Address were the Modbus-TCP Server is reachable

<b>int Port</b><br>
gets or sets the port of the Modbus-TCP Server (Standard is 502)

<b>bool UDPFlag</b><br>
Enables Modbus UDP (Modbus TCP will be disabled)

<b>byte UnitIdentifier</b><br>
Unit identifier (1 – 247; 0 for Broadcast) for Modbus-RTU (not needed for Modbus-TCP or Modbus-UDP)

<b>int Baudrate</b><br>
Baudrate for Modbus-RTU (serial-line); Standand is 9600