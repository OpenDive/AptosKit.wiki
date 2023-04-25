# MultiSignature

The ED25519 Multi-Signature

``` swift
public struct MultiSignature: EncodingProtocol, Equatable 
```

## Inheritance

[`EncodingProtocol`](./EncodingProtocol), `Equatable`

## Properties

### `signatures`

The signatures themselves

``` swift
public var signatures: [Signature]
```

### `bitmap`

The compact representation of which keys among a set of N possible keys have signed a given message

``` swift
public var bitmap: Data
```

## Methods

### `toBytes()`

Serialize the concatenated signatures and bitmap of an ED25519 Multi-signature instance to a Data object.

``` swift
public func toBytes() -> Data 
```

This function concatenates the signatures of the instance and serializes the concatenated signatures and bitmap to a Data object.

#### Returns

A Data object containing the serialized concatenated signatures and bitmap.

### `serialize(_:)`

Serializes an output instance using the given Serializer.

``` swift
public func serialize(_ serializer: Serializer) throws 
```

#### Parameters

  - serializer: The Serializer instance used to serialize the data.

#### Throws

An error if the serialization fails.
