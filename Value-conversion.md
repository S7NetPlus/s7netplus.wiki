## Value conversion between C# and S7 plc

* Read S7 Word:
```csharp
ushort result = (ushort)plc.Read("DB1.DBW0");
```

* Write S7 Word:
```csharp
ushort val = 40000;
plc.Write("DB1.DBW0", val);
```

* Read S7 Int / Dec, you need to use the method ConvertToShort():
```csharp
short result = ((ushort)plc.Read("DB1.DBW0")).ConvertToShort();
```

* Write S7 Int / Dec, you need to use the method ConvertToUshort():
```csharp
short value = -100;
plc.Write("DB1.DBW0", value.ConvertToUshort());
```

* Read S7 DWord:
```csharp
uint result = (uint)plc.Read("DB1.DBD40");
```

* Write S7 DWord:
```csharp
uint val = 1000;
plc.Write("DB1.DBD40", val);
```

* Read S7 Dint, you need to use ConvertToInt():
```csharp
int result2 = ((uint)plc.Read("DB1.DBD60")).ConvertToInt();
```

* Write S7 Dint:
```csharp
int value = -60000;
plc.Write("DB1.DBD60", value);
```

* Read S7 Real, you need to use ConvertToDouble():
```csharp
double result = ((uint)plc.Read("DB1.DBD40")).ConvertToDouble();
```

* Write S7 Real, you need to use ConvertToUInt():
```csharp
double val = 35.687;
plc.Write("DB1.DBD40", val.ConvertToUInt());
```

* Read S7 String
```csharp
// reads a string from DataBlock 156 at address 0 with a length of 50 characters
var tempString = plc.Read(DataType.DataBlock, 156, 0, VarType.StringEx, 50, 0);      
myString = tempString.ToString();
```

* Read Bool/Bit from byte
```csharp
// reads 1 byte from DataBlock 153 at address 0
myByte = plc.ReadBytes(DataType.DataBlock, 153, 0, 1); // myByte = 5 = 0000 0101
myByte.SelectBit(0)  // true
myByte.SelectBit(1)  // false
```

* Write bool/bit from byte
```csharp
// writes FALSE to DataBlock 157, startAddress 0, bitAddress 0
plc.WriteBit(DataType.DataBlock, 157, 0, 0, false);
```