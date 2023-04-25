# ModuleBundle

Aptos Blockchain Module Bundle

``` swift
public struct ModuleBundle: TransactionProtocol, Equatable 
```

## Inheritance

`Equatable`, [`TransactionProtocol`](./TransactionProtocol)

## Properties

### `tyArgs`

``` swift
public var tyArgs: [TypeTag]
```

## Methods

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> ModuleBundle 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```
