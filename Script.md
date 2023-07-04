# Script

``` swift
public struct Script: TransactionProtocol, Equatable 
```

## Inheritance

`Equatable`, [`TransactionProtocol`](./TransactionProtocol)

## Initializers

### `init(code:args:tyArgs:)`

``` swift
public init(code: Data, args: [ScriptArgument], tyArgs: [TypeTag]) 
```

## Properties

### `code`

The code for the script itself

``` swift
public var code: Data
```

### `args`

The arguments used for the script

``` swift
public var args: [ScriptArgument]
```

### `tyArgs`

The types used within the script

``` swift
public var tyArgs: [TypeTag]
```

## Methods

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> Script 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: Script, rhs: Script) -> Bool 
```
