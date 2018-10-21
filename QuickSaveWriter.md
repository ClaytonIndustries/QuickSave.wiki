## Create

> The specified root is immediately opened, loaded and then cached. Do not create multiple QuickSaveWriter's on the same root as they'll overwrite each others changes

> A QuickSaveException is raised if the root fails to open or load

Creates a new QuickSaveWriter, data can be encrypted by specifying a QuickSaveSettings object

``` C#
QuickSaveWriter.Create("RootName");
QuickSaveWriter.Create("RootName", settings);
```

## Write

> Writes are not saved to the underlying file until Commit is called

Writes an object to the specified key

``` C#
quickSaveWriter.Write<TypeToWrite>("KeyName", objectToWrite);
```

## Delete

Deletes the specified key if it exists

``` C#
quickSaveWriter.Delete("KeyName");
```

## Exists

Determines if the specified key exists

``` C#
quickSaveWriter.Exists("KeyName");
```

## GetAllKeys

Gets the names of all the keys

``` C#
quickSaveWriter.GetAllKeys();
```

## Commit

> A QuickSaveException is raised if the commit fails

Commits the changes to file

``` C#
quickSaveWriter.Commit();
```

## TryCommit

Attempts to commit the changes to file, returns a boolean value indicating whether the commit was successful

``` C#
quickSaveWriter.TryCommit();
```

## TrySave

> Static - you do not need to create an instance to call this

> This method is only intended for one off saves as it opens and closed the underlying file each time - if you need to save multiple values to the same root consider using a QuickSaveWriter instead

Attempts to save an object to a root under the specified key, data can be encrypted by specifying a QuickSaveSettings object. Returns a boolean value indicating whether the save was successful

``` C#
QuickSaveWriter.TrySave<TypeToSave>("RootName", "KeyName", objectToSave);
QuickSaveWriter.TrySave<TypeToSave>("RootName", "KeyName", objectToSave, settings);
```