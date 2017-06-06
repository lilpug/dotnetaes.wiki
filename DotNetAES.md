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
