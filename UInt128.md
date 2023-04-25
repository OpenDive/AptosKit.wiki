# UInt128

A 128-bit unsigned integer value type.
Storage is based upon a tuple of 2, 64-bit, unsigned integers.

``` swift
public struct UInt128 
```

## Inheritance

`BinaryInteger`, `Codable`, `Comparable`, `CustomDebugStringConvertible`, `CustomStringConvertible`, `Equatable`, `ExpressibleByIntegerLiteral`, `FixedWidthInteger`, `Hashable`, `Numeric`

## Initializers

### `init(upperBits:lowerBits:)`

Designated initializer for the UInt128 type.

``` swift
public init(upperBits: UInt64, lowerBits: UInt64) 
```

### `init()`

``` swift
public init() 
```

### `init?(_:)`

Initialize a UInt128 value from a string.
Returns `nil` if input cannot be converted to a UInt128 value.

``` swift
public init?(_ source: String) 
```

#### Parameters

  - source: the string that will be converted into a UInt128 value. Defaults to being analyzed as a base10 number, but can be prefixed with `0b` for base2, `0o` for base8 or `0x` for base16.

### `init(_truncatingBits:)`

Creates a UInt128 from a given value, with the input's value
truncated to a size no larger than what UInt128 can handle.
Since the input is constrained to an UInt, no truncation needs
to occur, as a UInt is currently 64 bits at the maximum.

``` swift
public init(_truncatingBits bits: UInt) 
```

### `init(bigEndian:)`

Creates an integer from its big-endian representation, changing the
byte order if necessary.

``` swift
public init(bigEndian value: UInt128) 
```

### `init(littleEndian:)`

Creates an integer from its little-endian representation, changing the
byte order if necessary.

``` swift
public init(littleEndian value: UInt128) 
```

### `init?(exactly:)`

``` swift
public init?<T : BinaryFloatingPoint>(exactly source: T) 
```

### `init(_:)`

``` swift
public init<T : BinaryFloatingPoint>(_ source: T) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: IntegerLiteralType) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

### `init(stringLiteral:)`

The required initializer of `ExpressibleByStringLiteral`.

``` swift
@available(swift, deprecated: 5.0, message: "The ExpressibleByStringLiteral conformance has been removed. Use failable initializer instead.", renamed: "init(_:)")
    public init(stringLiteral value: StringLiteralType) 
```

Note that the `ExpressibleByStringLiteral` conformance has been removed because it
does not handle failures gracefully and it always shadows the failable initializer in Swift 5.

## Properties

### `significantBits`

Counts up the significant bits in stored data.

``` swift
public var significantBits: UInt128 
```

### `nonzeroBitCount`

``` swift
public var nonzeroBitCount: Int 
```

### `leadingZeroBitCount`

``` swift
public var leadingZeroBitCount: Int 
```

### `bigEndian`

Returns the big-endian representation of the integer, changing the byte order if necessary.

``` swift
public var bigEndian: UInt128 
```

### `littleEndian`

Returns the little-endian representation of the integer, changing the byte order if necessary.

``` swift
public var littleEndian: UInt128 
```

### `byteSwapped`

Returns the current integer with the byte order swapped.

``` swift
public var byteSwapped: UInt128 
```

### `bitWidth`

``` swift
public static var bitWidth : Int 
```

### `words`

``` swift
public var words: [UInt] 
```

### `trailingZeroBitCount`

``` swift
public var trailingZeroBitCount: Int 
```

### `description`

``` swift
public var description: String 
```

### `debugDescription`

``` swift
public var debugDescription: String 
```

## Methods

### `addingReportingOverflow(_:)`

``` swift
public func addingReportingOverflow(_ rhs: UInt128) -> (partialValue: UInt128, overflow: Bool) 
```

### `subtractingReportingOverflow(_:)`

``` swift
public func subtractingReportingOverflow(_ rhs: UInt128) -> (partialValue: UInt128, overflow: Bool) 
```

### `multipliedReportingOverflow(by:)`

``` swift
public func multipliedReportingOverflow(by rhs: UInt128) -> (partialValue: UInt128, overflow: Bool) 
```

### `multipliedFullWidth(by:)`

``` swift
public func multipliedFullWidth(by other: UInt128) -> (high: UInt128, low: UInt128.Magnitude) 
```

### `dividedReportingOverflow(by:)`

``` swift
public func dividedReportingOverflow(by rhs: UInt128) -> (partialValue: UInt128, overflow: Bool) 
```

### `dividingFullWidth(_:)`

``` swift
public func dividingFullWidth(_ dividend: (high: UInt128, low: UInt128)) -> (quotient: UInt128, remainder: UInt128) 
```

### `remainderReportingOverflow(dividingBy:)`

``` swift
public func remainderReportingOverflow(dividingBy rhs: UInt128) -> (partialValue: UInt128, overflow: Bool) 
```

### `quotientAndRemainder(dividingBy:)`

``` swift
public func quotientAndRemainder(dividingBy rhs: UInt128) -> (quotient: UInt128, remainder: UInt128) 
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

### `fromUnparsedString(_:)`

Initialize a UInt128 value from a string.

``` swift
@available(swift, deprecated: 3.2, renamed: "init(_:)")
    public static func fromUnparsedString(_ source: String) throws -> UInt128 
```

#### Parameters

  - source: the string that will be converted into a UInt128 value. Defaults to being analyzed as a base10 number, but can be prefixed with `0b` for base2, `0o` for base8 or `0x` for base16.

## Operators

### `/`

``` swift
public static func /(lhs: UInt128, rhs: UInt128) -> UInt128 
```

### `/=`

``` swift
public static func /=(lhs: inout UInt128, rhs: UInt128) 
```

### `%`

``` swift
public static func %(lhs: UInt128, rhs: UInt128) -> UInt128 
```

### `%=`

``` swift
public static func %=(lhs: inout UInt128, rhs: UInt128) 
```

### `&=`

Performs a bitwise AND operation on 2 UInt128 data types.

``` swift
public static func &=(lhs: inout UInt128, rhs: UInt128) 
```

### `|=`

Performs a bitwise OR operation on 2 UInt128 data types.

``` swift
public static func |=(lhs: inout UInt128, rhs: UInt128) 
```

### `^=`

Performs a bitwise XOR operation on 2 UInt128 data types.

``` swift
public static func ^=(lhs: inout UInt128, rhs: UInt128) 
```

### `&>>=`

Perform a masked right SHIFT operation self.

``` swift
public static func &>>=(lhs: inout UInt128, rhs: UInt128) 
```

The masking operation will mask `rhs` against the highest
shift value that will not cause an overflowing shift before
performing the shift. IE: `rhs = 128` will become `rhs = 0`
and `rhs = 129` will become `rhs = 1`.

### `&<<=`

Perform a masked left SHIFT operation on self.

``` swift
public static func &<<=(lhs: inout UInt128, rhs: UInt128) 
```

The masking operation will mask `rhs` against the highest
shift value that will not cause an overflowing shift before
performing the shift. IE: `rhs = 128` will become `rhs = 0`
and `rhs = 129` will become `rhs = 1`.

### `+`

``` swift
public static func +(lhs: UInt128, rhs: UInt128) -> UInt128 
```

### `+=`

``` swift
public static func +=(lhs: inout UInt128, rhs: UInt128) 
```

### `-`

``` swift
public static func -(lhs: UInt128, rhs: UInt128) -> UInt128 
```

### `-=`

``` swift
public static func -=(lhs: inout UInt128, rhs: UInt128) 
```

### `*`

``` swift
public static func *(lhs: UInt128, rhs: UInt128) -> UInt128 
```

### `*=`

``` swift
public static func *=(lhs: inout UInt128, rhs: UInt128) 
```

### `==`

Checks if the `lhs` is equal to the `rhs`.

``` swift
public static func ==(lhs: UInt128, rhs: UInt128) -> Bool 
```

### `<`

``` swift
public static func <(lhs: UInt128, rhs: UInt128) -> Bool 
```
