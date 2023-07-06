# SignedTransaction

Aptos Blockchain Signed Transaction

``` swift
public struct SignedTransaction: KeyProtocol, Equatable 
```

## Inheritance

`Equatable`, [`KeyProtocol`](./KeyProtocol)

## Initializers

### `init(transaction:authenticator:)`

``` swift
public init(transaction: RawTransaction, authenticator: Authenticator) 
```

## Properties

### `transaction`

The transaction itself

``` swift
public var transaction: RawTransaction
```

### `authenticator`

The authenticator used to sign the transaction

``` swift
public var authenticator: Authenticator
```

## Methods

### `bytes()`

Outputs the SignedTransaction object itself into a serialized Data object output

``` swift
public func bytes() throws -> Data 
```

#### Returns

A Data object

### `verify()`

Verify a signed transaction using the associated authenticator.

``` swift
public func verify() throws -> Bool 
```

This function verifies the signed transaction using the associated authenticator.

#### Throws

An error of type AuthenticatorError indicating that the transaction cannot be verified.

#### Returns

A Boolean value indicating whether the transaction is valid or not.

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> SignedTransaction 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```
