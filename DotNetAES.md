## Introduction

DotNetAES is an AES CBC .NET wrapper which makes it easy to encrypt data, objects and files, it also utilises GZIP internally to help keep the encrypted data size as small as it can be.
<br /><br />

## Security Information

It is highly recommended that you keep your encryption key and IV's seperate. 

Its also recommended that you regenerate your IVs for every call of the encryption functions.
<br /><br />
## Getting Started
Download and reference the release DLL file in your project.

Add the following namespace and then your ready to use the functionality in the library.
```C#
using DotNetAES;
```

<br /><br />



## Encryption Functions

**NOTE: All encryption functions will accept the key and IV in either base64 string or byte array formats.**


### EncryptToString
This function encrypts a specified object into a base64 encrypted string.

Syntax
```C#
string EncryptToString(object data, object key, object IV)
```

Example Usage
```C#
string exampleString = "this is a test string.";

//Generates a key and IV for the example
string key = AES.CreateStringKey();
string IV = AES.CreateStringIV();

//Encrypts the string
string encryptedString = AES.EncryptToString(exampleString, key, IV);
```
