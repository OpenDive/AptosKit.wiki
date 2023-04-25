# ScriptArgument

Aptos Blockchain Script Argument

``` swift
public struct ScriptArgument: KeyProtocol, Equatable 
```

## Inheritance

`Equatable`, [`KeyProtocol`](./KeyProtocol)

## Properties

### `u8`

UInt8 Variant

``` swift
public static let u8: Int = 0
```

### `u64`

UInt64 Variant

``` swift
public static let u64: Int = 1
```

### `u128`

UInt128 Variant

``` swift
public static let u128: Int = 2
```

### `address`

AccountAddress Variant

``` swift
public static let address: Int = 3
```

### `u8Vector`

Vector Variant

``` swift
public static let u8Vector: Int = 4
```

### `bool`

Boolean Variant

``` swift
public static let bool: Int = 5
```

### `u16`

UInt16 Variant

``` swift
public static let u16: Int = 6
```

### `u32`

UInt32 Variant

``` swift
public static let u32: Int = 7
```

### `u256`

UInt256 Variant

``` swift
public static let u256: Int = 8
```

### `variant`

The variant value itself

``` swift
public var variant: Int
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
