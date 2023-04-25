# StructTag

Struct Type Tag

``` swift
public struct StructTag: TypeProtcol, Equatable 
```

## Inheritance

`Equatable`, [`TypeProtcol`](./TypeProtcol)

## Methods

### `fromStr(_:)`

Deserialize a StructTag instance from a string representation.

``` swift
public static func fromStr(_ typeTag: String) throws -> StructTag 
```

This function deserializes the given string representation of a StructTag instance to a StructTag object.

#### Parameters

  - typeTag: A string representation of the StructTag instance to be deserialized.

#### Throws

An AptosError indicating that the given string representation is invalid and cannot be deserialized to a StructTag instance.

#### Returns

A StructTag instance that has been deserialized from the given string representation.

### `variant()`

``` swift
public func variant() -> Int 
```

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> StructTag 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func ==(lhs: StructTag, rhs: StructTag) -> Bool 
```
