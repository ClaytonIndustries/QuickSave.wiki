> QuickSave is built on the concept of roots and keys

## Roots

> Roots map to filenames and hence must not contain characters that are not allowed in filenames

Roots are the top level grouping for a collection of data and are equivalent to filenames

## Keys

> The same key cannot exist more than once under a root

Keys identify data that is stored under a root, a root can contain many keys

This can be visualised as follows

- Root1
  - Key1
  - Key2
  - Key3

## Supported Types

> Unity Engine types must be top level, i.e they cannot be nested inside other objects. 
> Types must have a parameterless public constructor in order to be deserialised

Primatives and custom objects are supported as long as they have public properties that can be serialised. The following Unity Engine types are supported

* Bounds
* Color
* Color32
* Matrix4x4
* Quaternion
* Rect
* Sprite
* Texture2D
* Vector2
* Vector3
* Vector4

## Encryption

> Once a root is encrypted all subsequent reads / writes must specify the encryption method used and the password if applicable

Encryption is applied to the whole root rather than individual keys

##  Save Location

Files are saved into the location specified by [Application.PersistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html)