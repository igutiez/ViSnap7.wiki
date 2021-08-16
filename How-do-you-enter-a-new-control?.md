The way to insert a new control is very simple once the control respects two rules:
- You must have certain variables declared, whether you use them or not.
- Must have the UpdateControl method declared.

The properties or public variables within the class are:
- Public Property PLC_Number As Integer
- Public Property PLC_DataArea As General.DataArea
- Public Property PLC_DB As Integer
- Public Property PLC_Byte As Integer
- Public Property PLC_DataType As General.DataType
- Public Property PLC_Bit As Integer
- Public Property PLC_Length As Integer

Once the class with these characteristics is created, it can be inserted into _ControlList.PlcControlTypes_
