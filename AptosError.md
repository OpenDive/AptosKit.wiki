# AptosError

``` swift
public enum AptosError: Swift.Error, Equatable 
```

## Inheritance

`Equatable`, `Swift.Error`

## Enumeration Cases

### `other`

``` swift
case other(String)
```

### `invalidDataValue`

``` swift
case invalidDataValue(supportedType: String)
```

### `doesNotConformTo`

``` swift
case doesNotConformTo(protocolType: String)
```

### `unexpectedValue`

``` swift
case unexpectedValue(value: String)
```

### `stringToDataFailure`

``` swift
case stringToDataFailure(value: String)
```

### `stringToUInt256Failure`

``` swift
case stringToUInt256Failure(value: String)
```

### `unexpectedLargeULEB128Value`

``` swift
case unexpectedLargeULEB128Value(value: String)
```

### `unexpectedEndOfInput`

``` swift
case unexpectedEndOfInput(requested: String, found: String)
```

### `invalidLength`

``` swift
case invalidLength
```

### `lengthMismatch`

``` swift
case lengthMismatch
```

### `invalidPublicKey`

``` swift
case invalidPublicKey
```

### `invalidType`

``` swift
case invalidType(type: String)
```

### `invalidAuthenticatorType`

``` swift
case invalidAuthenticatorType
```

### `invalidSeedLength`

``` swift
case invalidSeedLength
```

### `keysCountOutOfRange`

``` swift
case keysCountOutOfRange(min: Int, max: Int)
```

### `thresholdOutOfRange`

``` swift
case thresholdOutOfRange(min: Int, max: Int)
```

### `noContentInKey`

``` swift
case noContentInKey
```

### `notImplemented`

``` swift
case notImplemented
```

### `invalidTransactionType`

``` swift
case invalidTransactionType
```

### `invalidVariant`

``` swift
case invalidVariant
```

### `invalidDerivationPath`

``` swift
case invalidDerivationPath
```

### `invalidUrl`

``` swift
case invalidUrl(url: String)
```

### `invalidJsonData`

``` swift
case invalidJsonData
```

### `missingAccountAddressKey`

``` swift
case missingAccountAddressKey
```

### `missingPrivateKey`

``` swift
case missingPrivateKey
```

### `seedModeIncompatibleWithEd25519Bip32BasedSeeds`

``` swift
case seedModeIncompatibleWithEd25519Bip32BasedSeeds(seedMode: String)
```

### `invalidAddressLength`

``` swift
case invalidAddressLength
```

### `aggregatorPathNotFound`

``` swift
case aggregatorPathNotFound(path: String)
```

### `couldNotDecodeKey`

``` swift
case couldNotDecodeKey(key: String)
```

### `invalidSequenceNumber`

``` swift
case invalidSequenceNumber
```

### `transactionTimedOut`

``` swift
case transactionTimedOut(hash: String)
```

### `restError`

``` swift
case restError
```
