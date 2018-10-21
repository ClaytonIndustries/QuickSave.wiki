## Reading

There are a few different ways of reading files depending on the scenario

### Use QuickSaveRaw to read files that are plain text or contain binary content such as images

``` C#
QuickSaveRaw.LoadString("File.txt");
QuickSaveRaw.LoadBytes("File.png");
```

### Use QuickSaveRoot to deserialise a root that was previously written by QuickSaveRoot.Save

``` C#
QuickSaveRoot.Load("RootName");
```

### Use QuickSaveReader to read one or more items from a root that was previously written by a QuickSaveWriter

``` C#
QuickSaveReader reader = QuickSaveReader.Create("RootName");
var item1 = reader.Read<string>("Key1");
var item2 = reader.Read<string>("Key2");
var item3 = reader.Read<string>("Key3");
var item4 = reader.Read<string>("Key4");
```

## Writing

There are a few different ways of writing files depending on the scenario

### Use QuickSaveRaw to write files that are plain text or contain binary content such as images

``` C#
QuickSaveRaw.SaveString("File.txt", aString);
QuickSaveRaw.SaveBytes("File.png", aByteArray);
```

### Use QuickSaveRoot to serialise a single object to a root

``` C#
QuickSaveRoot.Save("RootName", anObject);
```

### Use QuickSaveWriter to write one or more items to a root under different keys

``` C#
QuickSaveWriter.Create("RootName")
               .Write("Key1", item1)
               .Write("Key2", item2)
               .Write("Key3", item3)
               .Write("Key4", item4)
               .Commit();
```

## Encryption

Most save / load or read / write methods have an overload that enables you to specify a QuickSaveSettings object which indicates which type of encryption / decryption to use