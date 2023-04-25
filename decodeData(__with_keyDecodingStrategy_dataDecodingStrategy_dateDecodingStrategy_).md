# decodeData(\_:with:keyDecodingStrategy:dataDecodingStrategy:dateDecodingStrategy:)

Decode a data object using `JSONDecoder.decode()`.

``` swift
public func decodeData<T: Decodable>(
        _ type: T.Type = T.self,
        with data: Data,
        keyDecodingStrategy: JSONDecoder.KeyDecodingStrategy = .useDefaultKeys,
        dataDecodingStrategy: JSONDecoder.DataDecodingStrategy = .deferredToData,
        dateDecodingStrategy: JSONDecoder.DateDecodingStrategy = .deferredToDate
    )
```

## Parameters

  - type: The type of `T` that the data will decode to.
  - data: `Data` input object.
  - keyDecodingStrategy: Default is `.useDefaultKeys`.
  - dataDecodingStrategy: Default is `.deferredToData`.
  - dateDecodingStrategy: Default is `.deferredToDate`.

## Returns

Decoded data of `T` type.
