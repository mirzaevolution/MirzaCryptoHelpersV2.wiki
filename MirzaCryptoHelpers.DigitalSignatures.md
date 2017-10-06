# MirzaCryptoHelpers.DigitalSignatures Namespace

Currently, there's only one class available under this namespace. That is, RSADataSignature that has two methods:
```csharp
public static byte[] SignData(byte[] dataToSign, HashAlgorithm hashAlgorithm, string privateKeyXml)
public static bool VerifyData(byte[] originalData, byte[] signedData, HashAlgorithm hashAlgorithm, string publicKeyXml)
```
To get the privateKeyXml and publickKeyXml, you must call GenerateKeys method under RSACrypto class. For the hashAlgorithm, you can use any enumeration value from HashAlgorithm enum:
```csharp
  public enum HashAlgorithm
    {
        MD5,
        SHA1,
        SHA256,
        SHA384,
        SHA512
    }
```

Add namespaces first:
```csharp
using MirzaCryptoHelpers.DigitalSignatures;
using MirzaCryptoHelpers.AsymmetricCryptos; //for GenerateKeys
using MirzaCryptoHelpers.Common; //for BitHelpers class
```

### Sign Data
```csharp
byte[] dataToSign = BitHelpers.ConvertStringToBytes("Sign me please!!!");
SessionKeys = new RSACrypto().GenerateKeys();
byte[] digitalSignature = RSADataSignature.SignData(dataToSign, HashAlgorithm.SHA256, sessionKeys.PrivateKeyXml);
//result: digital signature in bytes
```

### Verify Data (Digital Signature)
```csharp
byte[] originalData = BitHelpers.ConvertStringToBytes("Sign me please!!!");
bool valid = RSADataSignature.VerifyData(originalData, digitalSignature, HashAlgorithm.SHA256, sessionKeys.PublicKeyXml);
//result: either true or false
```
