# MirzaCrypoHelpers.Common/BitHelpers.cs

Under **MirzaCryptoHelpers.Common** namespace, there is one static class called BitHelpers that contains all conversion related operations. 

Add namespace first.
```csharp
using MirzaCryptoHelpers.Common;
```
###  Generate Random Numbers
To generate random numbers, you must pass in the length of bytes to GenerateRandomNumbers method.
If length is less than or equal to 0 InvalidOperationException will be thrown.
```csharp
byte[] bytes = BitHelpers.GenerateRandomNumbers(10);
//result: byte[10] { 139, 145, 165, 96, 238, 172, 120, 191, 109, 46 }
```

### Convert String To Bytes
To convert a given length of string to bytes, simply pass in the string to ConvertStringToBytes method.
If string is null/empty, ArgumentNullException will be thrown.
```csharp
string name = "Mirza Ghulam Rasyid";
byte[] nameInBytes = BitHelpers.ConvertStringToBytes(name);
//result: byte[19] { 77, 105, 114, 122, 97, 32, 71, 104, 117, 108, 97, 109, 32, 82, 97, 115, 121, 105, 100 }
```

### Convert Bytes To String
If you have done String To Bytes conversion and want to convert it back, call ConvertBytesToString method and pass in the bytes value. Null/empty parameter will throw ArgumentNullException.
```csharp
string nameInString = BitHelpers.ConvertBytesToString(nameInBytes); //see code above..
//result: Mirza Ghulam Rasyid
```

### Convert To Base64 String
To convert to base64 string format, simply call ConvertToBase64String method and pass in value in bytes.
If you pass in null/empty value, ArgumentNullException will be thrown.
```csharp
//from the code above, we still have variable nameInBytes that holds data of name variable in bytes.
string base64String = BitHelpers.ConvertToBase64String(nameInBytes);
//result: Brp2DcoSdPV/x7p9CXW7CQ==
```

### Convert From Base64 String to Normal String
After you've converted your string to base64 string, you can convert it back to original by calling ConvertFromBase64String method and pass in valid paramater. 
If you pass in null/empty parameter, ArgumentNullException will be thrown. 
If you pass in invalid data, conversion will fail and null will be returned.
```csharp
byte[] fromBase64String = BitHelpers.ConvertFromBase64String("Brp2DcoSdPV/x7p9CXW7CQ==");
//result: byte[16] { 6, 186, 118, 13, 202, 18, 116, 245, 127, 199, 186, 125, 9, 117, 187, 9 }
//you can call ConvertBytesToString to get the normal string..
```

### Create Secure Password From Pre-existing Input
When you want to encrypt/decrypt data, this method will be used to convert your input using Password Based Key Derivation Function (PBKDF) RFC2898. You can call CreateSecurePassword and pass in input string, size (default is 16) and iteration (default is 10,000).
```csharp
byte[] password = BitHelpers.CreateSecurePassword("Hello");
//or
byte[] password = BitHelpers.CreateSecurePassword("Hello", 32);
//or
byte[] password = BitHelpers.CreateSecurePassword("Hello", 32, 15000);
//you can also pass hash algorithm that implements IHash interface
//reside in MirzaCryptoHelpers.Hashings
//BitHelpers.CreateSecurePassword("Hello",new SHA512Crypto())
//or if you want to add more iteration
//BitHelpers.CreateSecurePassword("Hello",new SHA512Crypto(),15000)
```

### Convert To Binary
There are many methods to use to perform binary conversion. You can convert string, char, short, int, long to binary but when you use number in string format "20" it'll be converted to UTF-8 encoding string format ("110010 110000"). And when you convert number in short/int/long it'll use natural conversion. Ex: 20 will be converted to 10100 not "110010 110000".
```csharp
string stringInBin = BitHelpers.ConvertToBinary("hello20"); 
//result: 1101000 1100101 1101100 1101100 1101111 110010 110000
string charInBin = BitHelpers.ConvertToBinary('a');
//result: 1100001
string numberInBin = BitHelpers.ConvertToBinary(20);
//result: 10100 - you can use short/int/long datatype too!
```

### Convert From Binary
After you've converted string/char/short/int/long datatype to binary, you can convert it back using BitHelpers.ConvertFromBinary methods which can accept parameter in binary string and out parameter for array of long or string. If you pass invalid binary string, null/empty value will be returned to out parameter and it will return false. 
This sample converts stringInBin from previous sample to original value. 
```csharp
string fromBin = "";
bool success = BitHelpers.ConvertFromBinary(stringInBin, out fromBin);
//result: 
//success -> true
//fromBin -> "hello20"
```

### Convert To/From Octal and Hexadecimal
Basically these methods and their overloaded versions work just the same as **Convert To/From Binary**. One thing to note, if you convert short/int/long to binary/octal/hexadecimal you will get the exact calculation not the UTF-8 encoding value.
