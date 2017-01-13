<b>ModbusClient(string ipAddress, int port)</b><br>
Constructor - Executed when object is created<br>
Parameter ipAddress: IP-Address of Modbus-TCP Server<br>
Parameter port: Port of Modbus-TCP Server listening

<b>ModbusClient(string serialPort)</b><br>
Constructor - Executed when object is created - for serial line connection (RTU)<br>
Parameter serialPort: Serial-Port Name e.G. "COM1"

<b>ModbusClient()</br><br>
Constructor - Executed when Object is created

<b>void Connect()</b><br>
Connects to the Modbus-TCP Server or Modbus-RTU Slave

<b>void Connect(string ipAddress, int port)</b><br>
Connects to the Modbus-TCP Server with a different IP-Address or Port as specified in constructor<br>
Parameter ipAddress: IP-Address of Modbus-TCP Server<br>
Parameter port: Port of Modbus-TCP Server listening

<b>bool[] ReadDiscreteInputs(int startingAddress, int quantity)</b><br>
Read discrete Inputs from Server (Function Code 2)

<b>bool[] ReadCoils(int startingAddress, int quantity)</b><br>
Read coils from Server (Function Code 1)

<b>int[] ReadHoldingRegisters(int startingAddress, int quantity)</b><br>
Read holding registers from Server (Function Code 3)

<b>int[] ReadInputRegisters(int startingAddress, int quantity)</b><br>
Read Input registers from Server (Function Code 4)

<b>void WriteSingleCoil(int startingAddress, bool value)</b><br>
Write single Coil to Server (Function Code 5)

<b>void WriteSingleRegister(int startingAddress, int value)</b><br>
Write single Register to Server (Function Code 6)

<b>void WriteMultipleCoils(int startingAddress, bool[] values)</b><br>
Write multiple coils to Server (Function Code 15)

<b>void WriteMultipleRegisters(int startingAddress, int[] values)</b><br>
Write multiple registers to server (Function Code 16)

<b>int[] ReadWriteMultipleRegisters(int startingAddressRead, int quantityRead, int startingAddressWrite, int quantityWrite)</b><br>
Reads and Writes Multiple Registers (Function Code 23)

<b>void Disconnect()</b><br>
close connection to Server

<b>static float ConvertRegistersToFloat(int[] registers)</b><br>
Converts two registers into float value - can be used to read float values from server<br>
First sent Register must be the "Low Register" - Second "High Register"<br>
Parameter int[] registers: Two Registers will be connected for the float value<br>
Example to read float values from server:<br>
EasyModbus.ModbusClient.ConvertRegistersToFloat(modbusClient.ReadHoldingRegisters(19,2));

<b>static float ConvertRegistersToFloat(int[] registers, RegisterOrder registerOrder)</b><br>
Converts two registers into float value - can be used to read float values from server<br>
Parameter int[] registers: Two Registers will be connected for the float value<br>
Parameter RegisterOrder registerOrder: The order of High Register and Low Register can determined<br>
Example to read float values from server:<br>
EasyModbus.ModbusClient.ConvertRegistersToFloat(modbusClient.ReadHoldingRegisters(19,2), RegisterOrder.LowHigh);

<b>static Int32 ConvertRegistersToDouble(int[] registers)</b><br>
Converts two registers into 32Bit value - can be used to read Dauble values from server<br>
First sent Register must be the "Low Register" - Second "High Register"<br>
Parameter int[] registers: Two Registers will be connected for the double value<br>
Example to read double values from server:<br>
EasyModbus.ModbusClient.ConvertRegistersToDouble(modbusClient.ReadHoldingRegisters(19,2));

<b>static float ConvertRegistersToDouble(int[] registers, RegisterOrder registerOrder)</b><br>
Converts two registers into 32Bit value - can be used to read double values from server<br>
Parameter int[] registers: Two Registers will be connected for the double value<br>
Parameter RegisterOrder registerOrder: The order of High Register and Low Register can determined<br>
Example to read double values from server:<br>
EasyModbus.ModbusClient.ConvertRegistersToDouble(modbusClient.ReadHoldingRegisters(19,2), RegisterOrder.LowHigh);

<b>static int[] ConvertFloatToTwoRegisters(float floatValue)</b><br>
Converts float value into two registers - can be used to write float values to server<br>
Example to write float value into server:<br>
modbusClient.WriteMultipleRegisters(24, EasyModbus.ModbusClient.ConvertFloatToTwoRegisters((float)1.22));

<b>static int[] ConvertFloatToTwoRegisters(float floatValue, RegisterOrder registerOrder)</b><br>
Converts float value into two registers - can be used to write float values to server<br>
Parameter RegisterOrder registerOrder: The order of High Register and Low Register can determined<br>
Example to write float value into server:<br>
modbusClient.WriteMultipleRegisters(24, EasyModbus.ModbusClient.ConvertFloatToTwoRegisters((float)1.22), RegisterOrder.LowHigh);<br>

<b>static int[] ConvertDoubleToTwoRegisters(Int32 doubleValue)</b><br>
Converts 32Bit value into two registers - can be used to write double values to server<br>
Example to write double value into server:<br>
modbusClient.WriteMultipleRegisters(24, EasyModbus.ModbusClient.ConvertDoubleToTwoRegisters((Int32)122546));

<b>static int[] ConvertDoubleToTwoRegisters(Int32 doubleValue, RegisterOrder registerOrder)</b><br>
Converts 32Bit value into two registers - can be used to write double values to server<br>
Parameter RegisterOrder registerOrder: The order of High Register and Low Register can determined<br>
Example to write double value into server:<br>
modbusClient.WriteMultipleRegisters(24, EasyModbus.ModbusClient.ConvertDoubleToTwoRegisters((Int32)122546), RegisterOrder.LowHigh);

<b>public static string ConvertRegistersToString(int[] registers, int offset, int stringLength)</b><br>
Converts 16 – Bit Register values to String<br>
registers – Register array received via Modbus<br>
offset – First Register containing the String to convert<br>
stringLength – number of characters in String (must be even)<br>
returns: Converted String

<b>public static int[] ConvertStringToRegisters(string stringToConvert)</b><br>
Converts a String to 16 – Bit Registers<br>
registers – Register array received via Modbus<br>
returns: Converted String

<b>static UInt16 calculateCRC(byte[] data, UInt16 numberOfBytes, int startByte)</b><br>
Caclculates CRC-Checksum for Modbus-RTU. Only needed for internal use