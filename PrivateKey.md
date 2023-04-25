# PrivateKey

The ED25519 Private Key

``` swift
public struct PrivateKey: Equatable, KeyProtocol, CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`, `Equatable`, [`KeyProtocol`](./KeyProtocol)

## Initializers

### `init(key:)`

``` swift
public init(key: Data) 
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

### `hex()`

Converts the private key to a hexadecimal string.

``` swift
public func hex() -> String 
```

> 

#### Returns

A string representation of the private key in hexadecimal format, with a "0x" prefix.

### `fromHex(_:)`

Creates a PrivateKey instance from a hex string.

``` swift
public static func fromHex(_ value: String) -> PrivateKey 
```

> 

#### Parameters

  - value: A string representing the private key in hexadecimal format.

#### Returns

A PrivateKey instance representing the private key.

### `publicKey()`

Calculates the corresponding public key for this private key instance using the Ed25519 algorithm.

``` swift
public func publicKey() throws -> PublicKey 
```

> 

#### Throws

An error if the calculation of the public key fails, or if the public key cannot be used to create a PublicKey instance.

#### Returns

A PublicKey instance representing the public key associated with this private key.

### `random()`

Generates a new random private key using the Ed25519 algorithm.

``` swift
public static func random() throws -> PrivateKey 
```

> 

#### Throws

An error if the generation of the key pair fails or if the generated private key cannot be used to create a PrivateKey instance.

#### Returns

A new PrivateKey instance with a randomly generated private key.

### `sign(data:)`

Signs a message using this private key and the Ed25519 algorithm.

``` swift
public func sign(data: Data) throws -> Signature 
```

> 

#### Parameters

  - data: The message to be signed.

#### Throws

An error if the signing operation fails or if the resulting signature cannot be used to create a Signature instance.

#### Returns

A Signature instance representing the signature for the message.

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> PrivateKey 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: PrivateKey, rhs: PrivateKey) -> Bool 
```
