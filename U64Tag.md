# U64Tag

UInt64 Type Tag

``` swift
public struct U64Tag: TypeProtcol, Equatable 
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
public static func deserialize(from deserializer: Deserializer) throws -> U64Tag 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func ==(lhs: U64Tag, rhs: U64Tag) -> Bool 
```
