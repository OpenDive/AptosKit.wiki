# Signature

The ED25519 Signature

``` swift
public struct Signature: Equatable, KeyProtocol, CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`, `Equatable`, [`KeyProtocol`](./KeyProtocol)

## Properties

### `description`

``` swift
public var description: String 
```

## Methods

### `data()`

``` swift
public func data() -> Data 
```

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> Signature 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: Signature, rhs: Signature) -> Bool 
```
