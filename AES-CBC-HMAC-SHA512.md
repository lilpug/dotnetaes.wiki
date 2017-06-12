## IV Information

The AESHMAC512 algorithm does use IV's but it combines them with the data which means it will be a different IV per encrypted data item.


## Generation Functions

### CreateStringAuthenticationKey

This function generates an authentication key for the HMAC SHA512 algorithm and returns it in base64 string format.

Syntax
```C#
string CreateStringAuthenticationKey()
```

Normal Example
```C#
// Generates an authentication key for the example
string authKey = AESHMAC512.CreateStringAuthenticationKey();
```

### CreateByteAuthenticationKey

This function generates an authentication key for the HMAC SHA512 algorithm and returns it in a byte array format.

Syntax
```C#
byte[] CreateByteAuthenticationKey()
```

Normal Example
```C#
// Generates an authentication key for the example
byte[] authKey = AESHMAC512.CreateByteAuthenticationKey();
```


### CreateStringAESKey

This function generates a 256 bit key for the AES CBC algorithm and returns it in a base64 string format.

Syntax
```C#
string CreateStringAESKey()
```

Normal Example
```C#
// Generates a AES CBC key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
```

### CreateByteAESKey

This function generates a 256 bit key for the AES CBC algorithm and returns it in a byte array format.

Syntax
```C#
byte[] CreateByteAESKey()
```

Normal Example
```C#
// Generates a AES CBC key for the example
byte[] cryptKey = AESHMAC512.CreateByteAESKey();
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
string exampleString = "this is a test string.";

// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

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
string exampleString = "this is a test string.";

// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

// Encrypts the string into bytes
byte[] encryptedBytes = AESHMAC512.EncryptToBytes(exampleString, cryptKey, authKey);
```


### SaveEncryptedFile
This function encrypts some supplied data and then saves it at the specified location.

Syntax
```C#
bool SaveEncryptedFile(string path, byte[] fileData, object cryptKey, object authKey)
```

Normal Example
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

// Reads the file data like normal
byte[] file = File.ReadAllBytes("C:\1.jpg");

// Saves the loaded file data as an encrypted file
bool encryptedCheck = AESHMAC512.SaveEncryptedFile($@"C:\1_encrypted.jpg", file, cryptKey, authKey);
```


### LoadEncryptedFile
This function loads a file from the path specified and returns the encrypts version of it.

Syntax
```C#
byte[] LoadEncryptedFile(string path, object cryptKey, object authKey)
```

Normal Example
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

// Loads the file data and gets the encrypted version of it
byte[] encryptedCheck = AESHMAC512.LoadEncryptedFile($@"C:\1.jpg", cryptKey, authKey);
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
string exampleString = "this is a test string.";

// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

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
        // Generates a encryption key and the authentication key for the example
        string cryptKey = AESHMAC512.CreateStringAESKey();
        string authKey = AESHMAC512.CreateStringAuthenticationKey();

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
string exampleString = "this is a test string.";

int expirationSeconds = 30;

// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

// Encrypts the string
string encryptedString = AESHMAC512.EncryptToString(exampleString, cryptKey, authKey);

// Decrypts the string base64 encrypted string back into a string format if its within the 30 second limit from being encrypted, otherwise it will throw an authentication exception.
string decryptedString = AESHMAC512.DecryptToType<string>(encryptedString, cryptKey, authKey, expirationSeconds);
```



### SaveDecryptedFile
This function decrypts the supplied encryption string or byte array and saves it to a specified location.

Syntax
```C#
bool SaveDecryptedFile(string path, byte[] fileData, object cryptKey, object authKey)
bool SaveDecryptedFile(string path, byte[] fileData, object cryptKey, object authKey, int maxSecondsDifference)
```

Normal Example
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

// Loads the encrypted files data
byte[] encryptedFile = File.ReadAllBytes($@"C:\1.jpg");

// Saves the loaded encrypted data into a decrypted file
bool decryptedCheck = AESHMAC512.SaveDecryptedFile($@"C:\1_decrypted.jpg", encryptedFile, cryptKey, authKey);
```

Expiration Example
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

int expirationSeconds = 30;

// Loads the encrypted files data
byte[] encryptedFile = File.ReadAllBytes($@"C:\1.jpg");

// Saves the loaded encrypted data into a decrypted file if its within the 30 second limit from being encrypted, otherwise throws an Authentication exception.
bool decryptedCheck = AESHMAC512.SaveDecryptedFile($@"C:\1_decrypted.jpg", encryptedFile, cryptKey, authKey, expirationSeconds);
```



### LoadDecryptedFile
This function loads an encrypted file from the specified location, decrypts it and then returns the data for it.

Syntax
```C#
byte[] LoadDecryptedFile(string path, object cryptKey, object authKey)
byte[] LoadDecryptedFile(string path, object cryptKey, object authKey, int maxSecondsDifference)
```

Normal Example
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

// Loads the encrypted data and decrypts it into a byte array
byte[] decryptedCheck = AESHMAC512.LoadDecryptedFile($@"C:\1_encrypted.jpg", cryptKey, authKey);
```


Expiration Example
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

int expirationSeconds = 30;

// Loads the encrypted data and decrypts it into a byte array if its within the 30 second limit from being encrypted, otherwise throws an Authentication exception.
byte[] decryptedCheck = AESHMAC512.LoadDecryptedFile($@"C:\1_encrypted.jpg", cryptKey, authKey, expirationSeconds);
```


## DataTable Extension Functions

The following DataTable will be used in all examples below.
```C#
DataTable dt = new DataTable()
{
	Columns =
	{
		"column_one","column_two", "column_three", "column_four", "column_five", "column_iv",
	},
	Rows =
	{
		{ "one", "two", "three", "four", "five" },
		{ "one2", "two2", "three2", "four2", "five2" },
		{ "3one", "t3wo", "three3", "four3", "five3" },
		{ 2, 3, 4, 5, 6 },
		{ DateTime.Now, 2, 3 },
	}
};
```

To start using the DataTable extension functions add the following namespace.
```C#
using DotNetAES.Extensions;
```

### AESHMAC512Encrypt
This function encrypts all the columns in a DataTable.

Syntax
```C#
DataTable AESHMAC512Encrypt(this DataTable data, object cryptKey, object authKey)
```

Example Usage
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

// Encrypts the DataTable and returns it
dt = dt.AESHMAC512Encrypt(cryptKey, authKey);
```


### AESHMAC512EncryptIgnore
This function encrypts all the columns in a DataTable except all column names in the ignore list.

Syntax
```C#
DataTable AESHMAC512EncryptIgnore(this DataTable data, object cryptKey, object authKey, params string[] ignoreColumns)
```

Example Usage
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

//Encrypts the DataTable and returns it
dt = dt.AESHMAC512EncryptIgnore(cryptKey, authKey, "column_two");
```


### AESHMAC512EncryptOnly
This function encrypts only the specified columns in a DataTable.

Syntax
```C#
DataTable AESHMAC512EncryptOnly(this DataTable data, object cryptKey, object authKey, params string[] onlyColumns)
```

Example Usage
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

//Encrypts the DataTable and returns it
dt = dt.AESHMAC512EncryptOnly(cryptKey, authKey, "column_two");
```





### AESHMAC512Decrypt
This function decrypts all the columns in a DataTable.

Syntax
```C#
DataTable AESHMAC512Decrypt(this DataTable data, object cryptKey, object authKey)
```

Example Usage
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

//Decrypts the DataTable and returns it
dt = dt.AESHMAC512Decrypt(cryptKey, authKey);
```


### AESHMAC512DecryptIgnore
This function decrypts all the columns in a DataTable except all column names in the ignore list.

Syntax
```C#
DataTable AESHMAC512DecryptIgnore(this DataTable data, object cryptKey, object authKey, params string[] ignoreColumns)
```

Example Usage
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

//Decrypts the DataTable and returns it
dt = dt.AESDecryptIgnore(cryptKey, authKey, "column_two");
```

### AESHMAC512DecryptOnly
This function decrypts only the specified columns in a DataTable.

Syntax
```C#
DataTable AESHMAC512DecryptOnly(this DataTable data, object cryptKey, object authKey, params string[] onlyColumns)
```

Example Usage
```C#
// Generates a encryption key and the authentication key for the example
string cryptKey = AESHMAC512.CreateStringAESKey();
string authKey = AESHMAC512.CreateStringAuthenticationKey();

//Decrypts the DataTable and returns it
dt = dt.AESHMAC512DecryptOnly(cryptKey, authKey, "column_two");
```


