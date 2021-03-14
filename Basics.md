## Writing

There are a few different ways of writing files depending on the scenario

### Use QuickSaveWriter to write one or more items to a root under different keys

``` C#
// Root / key names can be any identifier you like
// Items saved under keys can be simple primitives as in this example or complex objects
// You can write as many or as few keys as you like
// Call commit as the last action to persist the changes to file
var writer = QuickSaveWriter.Create("Player");
writer.Write("Points", 1600);
writer.Write("Coins", 56);
writer.Write("Lives", 5);
writer..Write("Name", "John Doe");
writer.Commit();

// You can also chain writes and commits together for readability
writer.Write("Points", 1600)
      .Write("Coins", 56)
      .Write("Lives", 5)
      .Write("Name", "John Doe")
      .Commit();
```

### Use QuickSaveRaw to write files that are contain text or binary content such as images

``` C#
// These can be used to write any arbitrary data to file, note that unlike the above you must specify a file extension here
QuickSaveRaw.SaveString("File.txt", aString);
QuickSaveRaw.SaveBytes("File.png", aByteArray);
```

## Reading

There are a few different ways of reading files depending on the scenario

### Use QuickSaveReader to read one or more items from a root

``` C#
// Here we read the data we saved in the section above
QuickSaveReader reader = QuickSaveReader.Create("Player");
var points = reader.Read<int>("Points");
var coins = reader.Read<int>("Coins");
var lives = reader.Read<int>("Lives");
var name = reader.Read<string>("Name");
```

### Use QuickSaveRaw to read files that contain text or binary content such as images

``` C#
QuickSaveRaw.LoadString("File.txt");
QuickSaveRaw.LoadBytes("File.png");
```