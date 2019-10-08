# OffsetSByte struct
Namespace: `MonoAudio`  
Assemblies: `MonoAudio.dll`

Represents an 8-bit signed integer in [Offset Binary](https://en.m.wikipedia.org/wiki/Offset_binary) format.  

```csharp
[StructLayout(LayoutKind.Explicit, Size = 1)]
public readonly struct OffsetSByte
```

# Remarks
The OffsetSByte value type represents integers with values ranging from negative 128 to positive 127.
Its internal representation is a `byte` field that holds actual binary that is represented in Offset Binary format.