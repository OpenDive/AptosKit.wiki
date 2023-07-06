# PublicKey

The ED25519 Public Key

``` swift
public struct PublicKey: Equatable, KeyProtocol, CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`, `Equatable`, [`KeyProtocol`](./KeyProtocol)

## Initializers

### `init(data:)`

``` swift
public init(data: Data) throws 
```

## Properties

### `LENGTH`

The length of the key in bytes

``` swift
public static let LENGTH: Int = 32
```

### `key`

The key itself

``` swift
public let key: Data
```

### `description`

``` swift
public var description: String 
```

## Methods

### `verify(data:signature:)`

Verify a digital signature for a given data using Ed25519 algorithm.

``` swift
public func verify(data: Data, signature: Signature) throws -> Bool 
```

This function verifies a digital signature provided by the Ed25519 algorithm for a given data and public key.

#### Parameters

  - data: The Data object to be verified.
  - signature: The Signature object containing the signature to be verified.

#### Throws

An error of type Ed25519Error.invalidSignature if the signature is invalid or an error occurred during verification.

#### Returns

A Boolean value indicating whether the signature is valid or not.

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> PublicKey 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: PublicKey, rhs: PublicKey) -> Bool 
```
