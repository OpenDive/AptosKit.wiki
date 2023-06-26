# PropertyMap

``` swift
public struct PropertyMap: ReadObjectProtocol 
```

## Inheritance

[`ReadObjectProtocol`](./ReadObjectProtocol)

## Initializers

### `init(properties:)`

``` swift
public init(properties: [Property]) 
```

## Properties

### `properties`

``` swift
public let properties: [Property]
```

### `structTag`

``` swift
public static let structTag: String = "0x4::property_map::PropertyMap"
```

## Methods

### `toTuple()`

``` swift
public func toTuple() throws -> ([String], [String], [Data]) 
```

### `parse(_:)`

``` swift
public static func parse(_ resource: JSON) throws -> PropertyMap 
```
