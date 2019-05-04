## IV Information

The AESHMAC512 algorithm does use IV's but it combines them with the data which means it will be a different IV per encrypted data item.


## Generation Functions

### CreateHMACAuthenticationStringKey

This function generates an authentication key for the HMAC SHA512 algorithm and returns it in base64 string format.

Syntax
```C#
string CreateHMACAuthenticationStringKey()
```

Normal Example
```C#
// Generates an authentication key for the example
string authKey = AESHMAC512.CreateHMACAuthenticationStringKey();
```

### CreateHMACAuthenticationByteKey

This function generates an authentication key for the HMAC SHA512 algorithm and returns it in a byte array format.

Syntax
```C#
byte[] CreateHMACAuthenticationByteKey()
```

Normal Example
```C#
// Generates an authentication key for the example
byte[] authKey = AESHMAC512.CreateHMACAuthenticationByteKey();
```


### CreateAESStringKey

This function generates a 256 bit key for the AES CBC algorithm and returns it in a base64 string format.

Syntax
```C#
string CreateAESStringKey()
```

Normal Example
```C#
// Generates a AES CBC key for the example
string cryptKey = AESHMAC512.CreateAESStringKey();
```

### CreateAESByteKey

This function generates a 256 bit key for the AES CBC algorithm and returns it in a byte array format.

Syntax
```C#
byte[] CreateAESByteKey()
```

Normal Example
```C#
// Generates a AES CBC key for the example
byte[] cryptKey = AESHMAC512.CreateAESByteKey();
```




## Encryption Functions

**NOTE: All encryption functions will accept the keys in either base64 string or byte array formats.**

### EncryptToString
This function encrypts a specified object into a base64 encrypted string.

Syntax
```C#
string EncryptToString(object data, object cryptKey, object authKey)
```

Normal Example
```C#
AESHMAC512 AESHMAC512 = new AESHMAC512();

string exampleString = "this is a test string.";

// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateAESStringKey();
string authKey = AESHMAC512.CreateHMACAuthenticationStringKey();

// Encrypts the string
string encryptedString = AESHMAC512.EncryptToString(exampleString, cryptKey, authKey);
```


### EncryptToBytes
This function encrypts a specified object into a byte array.

Syntax
```C#
byte[] EncryptToBytes(object data, object cryptKey, object authKey)
```

Normal Example
```C#
AESHMAC512 AESHMAC512 = new AESHMAC512();
string exampleString = "this is a test string.";

// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateAESStringKey();
string authKey = AESHMAC512.CreateHMACAuthenticationStringKey();

// Encrypts the string into bytes
byte[] encryptedBytes = AESHMAC512.EncryptToBytes(exampleString, cryptKey, authKey);
```


## Decryption Functions

**NOTE: All decryption functions will accept the keys in either base64 string or byte array formats.**

### DecryptToType
This function decrypts the supplied encryption string or byte array into a specified object type.

**Note: The type for the decryption MUST be the original type the data was before it was encrypted.**

Syntax
```C#
T DecryptToType<T>(object data, object cryptKey, object authKey)
T DecryptToType<T>(object data, object cryptKey, object authKey, int maxSecondsDifference)
```

Normal Example
```C#
AESHMAC512 AESHMAC512 = new AESHMAC512();

string exampleString = "this is a test string.";

// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateAESStringKey();
string authKey = AESHMAC512.CreateHMACAuthenticationStringKey();

// Encrypts the string
string encryptedString = AESHMAC512.EncryptToString(exampleString, cryptKey, authKey);

// Decrypts the string base64 encrypted string back into a string format
string decryptedString = AESHMAC512.DecryptToType<string>(encryptedString, cryptKey, authKey);
```

Object Example
```C#
// NOTE: for a class object to be encrypted it has to have the Serializable flag on it as thats how we process the data before encryption
[Serializable]
public class TestUser
{
	public string Name { get; set; }
	public int Age { get; set; }
}

private static bool ObjectEncryption()
{
       AESHMAC512 AESHMAC512 = new AESHMAC512();

       // Generates a encryption key and the authentication key for the example
       string cryptKey = AESHMAC512.CreateAESStringKey();
       string authKey = AESHMAC512.CreateHMACAuthenticationStringKey();

	// Creates an object
	TestUser user = new TestUser()
	{
		Name = "David",
		Age = 99
	};

	// Encrypts the user object into a string
	string encryptedString = AESHMAC512.EncryptToString(user, cryptKey, authKey);

	// Decrypts the it back into a user object
	TestUser decryptedObject = AESHMAC512.DecryptToType<TestUser>(encryptedString, cryptKey, authKey);
}
```

Expiration Example
**Note: This will work for all types like the functions above.**

```C#
AESHMAC512 AESHMAC512 = new AESHMAC512();

string exampleString = "this is a test string.";

int expirationSeconds = 30;

// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateAESStringKey();
string authKey = AESHMAC512.CreateHMACAuthenticationStringKey();

// Encrypts the string
string encryptedString = AESHMAC512.EncryptToString(exampleString, cryptKey, authKey);

// Decrypts the string base64 encrypted string back into a string format if its within the 30 second limit from being encrypted, otherwise it will throw an authentication exception.
string decryptedString = AESHMAC512.DecryptToType<string>(encryptedString, cryptKey, authKey, expirationSeconds);
```

