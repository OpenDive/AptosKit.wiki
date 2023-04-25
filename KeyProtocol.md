# KeyProtocol

``` swift
public protocol KeyProtocol: EncodingProtocol 
```

## Inheritance

[`EncodingProtocol`](./EncodingProtocol)

## Requirements

### serialize(\_:​)

Serializes an output instance using the given Serializer.

``` swift
func serialize(_ serializer: Serializer) throws
```

#### Parameters

  - serializer: The Serializer instance used to serialize the data.

#### Throws

An error if the serialization fails.

### deserialize(from:​)

Deserializes an output instance from a Deserializer.

``` swift
static func deserialize(from deserializer: Deserializer) throws -> Self
```

#### Parameters

  - deserializer: The Deserializer instance used to deserialize the data.

#### Throws

An error if the deserialization fails.

#### Returns

A new PrivateKey instance with the deserialized key data.
