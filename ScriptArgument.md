# ScriptArgument

Aptos Blockchain Script Argument

``` swift
public struct ScriptArgument: KeyProtocol, Equatable 
```

## Inheritance

`Equatable`, [`KeyProtocol`](./KeyProtocol)

## Initializers

### `init(_:_:)`

``` swift
public init(_ variant: UInt8, _ value: Any) throws 
```

## Properties

### `u8`

UInt8 Variant

``` swift
public static let u8: UInt8 = 0
```

### `u64`

UInt64 Variant

``` swift
public static let u64: UInt8 = 1
```

### `u128`

UInt128 Variant

``` swift
public static let u128: UInt8 = 2
```

### `address`

AccountAddress Variant

``` swift
public static let address: UInt8 = 3
```

### `u8Vector`

Vector Variant

``` swift
public static let u8Vector: UInt8 = 4
```

### `bool`

Boolean Variant

``` swift
public static let bool: UInt8 = 5
```

### `u16`

UInt16 Variant

``` swift
public static let u16: UInt8 = 6
```

### `u32`

UInt32 Variant

``` swift
public static let u32: UInt8 = 7
```

### `u256`

UInt256 Variant

``` swift
public static let u256: UInt8 = 8
```

### `variant`

The variant value itself

``` swift
public var variant: UInt8
```

### `value`

The value itself

``` swift
public var value: Any
```

## Methods

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> ScriptArgument 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: ScriptArgument, rhs: ScriptArgument) -> Bool 
```
