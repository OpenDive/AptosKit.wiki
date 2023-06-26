# ReadObjectProtocol

``` swift
public protocol ReadObjectProtocol: Hashable 
```

## Inheritance

`Hashable`

## Requirements

### structTag

``` swift
static var structTag: String 
```

### parse(\_:​)

``` swift
static func parse(_ resource: JSON) throws -> Self
```
