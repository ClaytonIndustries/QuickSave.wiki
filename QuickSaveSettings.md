Defines the settings for a [QuickSaveReader](https://github.com/ClaytonIndustries/QuickSave/wiki/QuickSaveReader) or [QuickSaveWriter](https://github.com/ClaytonIndustries/QuickSave/wiki/QuickSaveWriter)

``` C#
var settings = new QuickSaveSettings();
```

## SecurityMode

> AES is a secure encryption method, but this comes at the cost of speed

> Base64 is not a secure encryption method, it simply makes the file not human readable

The security mode used to encrypt / decrypt files - can be one of aes, base64 or none

``` C#
quickSaveSettings.SecurityMode;
```

## Password

If aes is selected as the security mode, specify a password to use as the encryption key

``` C#
quickSaveSettings.Password;
```

## Compression

The compression mode used on the file - can be either gzip or none

``` C#
quickSaveSettings.CompressionMode;
```