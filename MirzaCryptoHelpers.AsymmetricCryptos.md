# MirzaCryptoHelpers.AsymmetricCryptos Namespace

Under this namespace there's only one asymmetric algorithm being provided. That is, RSA algorithm. The core interface is called **IAsymmetricCrypto** interface that only contains three basic methods:
```csharp
SessionKeys GenerateKeys(int keySize);
byte[] Encrypt(byte[] data, string publicKeyXml, int keySize);
byte[] Decrypt(byte[] data, string privateKeyXml, int keySize);
```
Where **SessionKeys** itself is a class that has two properties for storing public/private key in xml:
```csharp
public string PublicKeyXml { get; set; }
public string PrivateKeyXml { get; set; }
```
You can also use **AsymmetricCrypto** class that one of its constructors receive **IAsymmetricCrypto** interface that can be used for dependency injection.

Add namespaces first
```csharp
using MirzaCryptoHelpers.AsymmetricCryptos;
using MirzaCryptoHelpers.Common; //for BitHelpers class
```
### Generate Keys For Encryption/Decryption
By default, it'll create key with size 2048, you can create with your own as long as in range of (384-16384) with skipsize 8. You must save these keys (maybe you can serialize them) so that you can decrypt your data with the private key. 
```csharp
SessionKeys sessionKeys = new RSACrypto().GenerateKeys();
//or
SessionKeys sessionKeys = new RSACrypto().GenerateKeys(4096);
``` 

### Encrypt Data
```csharp
byte[] dataInBytes = BitHelpers.ConvertStringToBytes("I am a key to encrypt!");
byte[] cipherBytes = new RSACrypto.Encrypt(dataInBytes, sessionKeys.PublicKeyXml);
//or 
byte[] cipherBytes = new RSACrypto.Encrypt(dataInBytes, sessionKeys.PublicKeyXml, 4096); 
```

### Decrypt Data
```csharp
byte[] plainBytes = new RSACrypto.Decrypt(cipherBytes, sessionKeys.PrivateKeyXml);
//or
byte[] plainBytes = new RSACrypto.Decrypt(cipherBytes, sessionKeys.PrivateKeyXml, 4096);
```

Any operation mentioned above will return null if there's an exception in generating session keys, encryption and decryption.