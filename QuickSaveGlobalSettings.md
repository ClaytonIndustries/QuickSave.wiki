## StorageLocation

The location where files should be written to - defaults to [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html)

``` C#
QuickSaveGlobalSettings.StorageLocation
```

## RegisterConverter

Register a new [JsonConverter](https://www.newtonsoft.com/json/help/html/CustomJsonConverter.htm) that controls how one or more types should be serialised

``` C#
QuickSaveGlobalSettings.RegisterConverter(converter);
```