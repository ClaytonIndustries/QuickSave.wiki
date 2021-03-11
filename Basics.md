## Writing

There are a few different ways of writing files depending on the scenario

### Use QuickSaveWriter to write one or more items to a root under different keys

``` C#
// Root / key names can be any identifier you like
// Items saved under keys can be simple primitives as in this example or complex objects
// Call commit as the last action to persist the changes to file
QuickSaveWriter.Create("Player")
               .Write("Points", 1600)
               .Write("Coins", 56)
               .Write("Lives", 5)
               .Write("Name", "John Doe")
               .Commit();
```

### Use QuickSaveRoot to serialise a single object to a root

``` C#
// Use this if you have a single complex object that you want to save
QuickSaveRoot.Save("RootName", anObject);
```

### Use QuickSaveRaw to write files that are plain text or contain binary content such as images

``` C#
// These can be used to write any arbitrary data to file, note that unlike the above you must specify a file extension here
QuickSaveRaw.SaveString("File.txt", aString);
QuickSaveRaw.SaveBytes("File.png", aByteArray);
```

## Reading

There are a few different ways of reading files depending on the scenario

### Use QuickSaveReader to read one or more items from a root that was previously written by a QuickSaveWriter

``` C#
// Here we read the data we saved in the section above
QuickSaveReader reader = QuickSaveReader.Create("Player");
var points = reader.Read<int>("Points");
var coins = reader.Read<int>("Coins");
var lives = reader.Read<int>("Lives");
var name = reader.Read<string>("Name");
```

### Use QuickSaveRoot to deserialise a root that was previously written by QuickSaveRoot.Save

``` C#
QuickSaveRoot.Load("RootName");
```

### Use QuickSaveRaw to read files that are plain text or contain binary content such as images

``` C#
QuickSaveRaw.LoadString("File.txt");
QuickSaveRaw.LoadBytes("File.png");
```

## Encryption

Most save / load or read / write methods have an overload that enables you to specify a QuickSaveSettings object which indicates which type of encryption / decryption to use