# Royalty

``` swift
public struct Royalty: ReadObjectProtocol 
```

## Inheritance

[`ReadObjectProtocol`](./ReadObjectProtocol)

## Initializers

### `init(numerator:denominator:payeeAddress:)`

``` swift
public init(
        numerator: Int,
        denominator: Int,
        payeeAddress: AccountAddress
    ) 
```

## Properties

### `numerator`

``` swift
public let numerator: Int
```

### `denominator`

``` swift
public let denominator: Int
```

### `payeeAddress`

``` swift
public let payeeAddress: AccountAddress
```

### `structTag`

``` swift
public static let structTag: String = "0x4::royalty::Royalty"
```

## Methods

### `parse(_:)`

``` swift
public static func parse(_ resource: JSON) throws -> Royalty 
```
