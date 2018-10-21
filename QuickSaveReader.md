## Create

> Should only be used to read files that were previously written by a QuickSaveWriter

> The specified root is immediately opened, loaded and then cached. If the root is written to after Create has been called you'll need to create a new QuickSaveReader to see the changes

> A QuickSaveException is raised if the root fails to open or load

Creates a new QuickSaveReader, data can be decrypted by specifying a QuickSaveSettings object

``` C#
QuickSaveReader.Create("RootName");
QuickSaveReader.Create("RootName", settings);
```

## Read

> A QuickSaveException is raised if the read fails

Reads an object under the specified key

``` C#
quickSaveReader.Read<TypeToRead>("KeyName");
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

Gets the names of all the keys

``` C#
quickSaveReader.GetAllKeys();
```

## TryLoad

> Static - you do not need to create an instance to call this

> This method is only intended for one off loads as it opens and closed the underlying file each time - if you need to load multiple values from the same root consider using a QuickSaveReader instead

Attempts to load an object from a root under the specified key, data can be decrypted by specifying a QuickSaveSettings object. Returns a boolean value indicating whether the load was successful

``` C#
QuickSaveReader.TryLoad<TypeToLoad>("RootName", "KeyName", out objectToLoad);
QuickSaveReader.TryLoad<TypeToLoad>("RootName", "KeyName", settings, out objectToLoad);
```