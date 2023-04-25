# U256Tag

UInt256 Type Tag

``` swift
public struct U256Tag: TypeProtcol, Equatable 
```

## Inheritance

`Equatable`, [`TypeProtcol`](./TypeProtcol)

## Methods

### `variant()`

``` swift
public func variant() -> Int 
```

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> U256Tag 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func ==(lhs: U256Tag, rhs: U256Tag) -> Bool 
```
