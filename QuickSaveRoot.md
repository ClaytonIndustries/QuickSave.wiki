## Save

> The file is overwritten if it exists

> A QuickSaveException is raised if the save fails

Saves an object to a root, data can be encrypted by specifying a QuickSaveSettings object

``` C#
QuickSaveRoot.Save<TypeToSave>("RootName", objectToSave);
QuickSaveRoot.Save<TypeToSave>("RootName", objectToSave, settings);
```

## Load

> Should only be used to load files that were previously written by QuickSaveRoot.Save

> A QuickSaveException is raised if the load fails

Loads the contents of the root into the specified object, data can be decrypted by specifying a QuickSaveSettings object

``` C#
QuickSaveRoot.Load<TypeToLoad>("RootName");
QuickSaveRoot.Load<TypeToLoad>("RootName", settings);
```

## Delete

Deletes the specified root if it exists

``` C#
QuickSaveRoot.Delete("RootName");
```

## Exists

Determines if the specified root exist

``` C#
QuickSaveRoot.Exists("RootName");
```

##  GetAllRoots

Gets the names of all roots that have been saved

``` C#
QuickSaveRoot.GetAllRoots();
```