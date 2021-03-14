## Create

> The specified root is immediately opened, loaded and then cached. If the root is written to after Create has been called you'll need to create a new QuickSaveReader to see the changes

> A QuickSaveException is raised if the root fails to open

Creates a new QuickSaveReader, data can be decrypted and or decompressed by specifying a [QuickSaveSettings](https://github.com/ClaytonIndustries/QuickSave/wiki/QuickSaveSettings) object

``` C#
QuickSaveReader.Create("RootName");
QuickSaveReader.Create("RootName", settings);
```

## Read

> A QuickSaveException is raised if the read fails

Reads an object under the specified key

``` C#
quickSaveReader.Read<TypeToRead>("KeyName");
// Or
quickSaveReader.Read<TypeToRead>("KeyName", (r) => { var objectToRead = r; });
```

## TryRead

Attempts to read an object under the specified key, returns a boolean value indicating whether the read was successful

``` C#
quickSaveReader.TryRead<TypeToRead>("KeyName", out objectToRead);
```

## Exists

Determines if the specified key exists

``` C#
quickSaveReader.Exists("KeyName");
```

## GetAllKeys

Gets the names of all the keys under this root

``` C#
quickSaveReader.GetAllKeys();
```