# TransactionArgument

Aptos Blockchain Transaction Argument

``` swift
public struct TransactionArgument<T: EncodingContainer> 
```

## Initializers

### `init(value:encoder:)`

``` swift
public init(
        value: T,
        encoder: @escaping (Serializer, T) throws -> Void
    ) 
```

## Properties

### `value`

The value itself

``` swift
public let value: T
```

### `encoder`

The encoder used for serializing the value

``` swift
public let encoder: (Serializer, T) throws -> ()
```

## Methods

### `encode()`

Encodes the value using the class's encoder

``` swift
public func encode() throws -> Data 
```

#### Returns

A Data object that's serialized
