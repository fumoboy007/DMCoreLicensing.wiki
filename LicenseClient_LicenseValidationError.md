# LicenseClient.LicenseValidationError

``` swift
public enum LicenseValidationError
```

## Inheritance

`Error`

## Enumeration Cases

### `deserializationFailure`

``` swift
case deserializationFailure(: Error?)
```

### `unsupportedKeyType`

``` swift
case unsupportedKeyType(internalKeyTypeID: Int)
```

### `invalidPublicKey`

``` swift
case invalidPublicKey(keyData: Data, error: Error?)
```

### `unknownPublicKey`

``` swift
case unknownPublicKey(: SecKey)
```

### `unsupportedSignatureAlgorithm`

``` swift
case unsupportedSignatureAlgorithm(internalSignatureAlgorithmID: Int)
```

### `invalidSignature`

``` swift
case invalidSignature(error: Error?)
```

### `missingSystemInformation`

``` swift
case missingSystemInformation
```

### `mismatchedDevice`

``` swift
case mismatchedDevice
```

### `missingData`

``` swift
case missingData
```
