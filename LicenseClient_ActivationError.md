# LicenseClient.ActivationError

``` swift
public enum ActivationError
```

## Inheritance

`Error`

## Enumeration Cases

### `missingSystemInformation`

``` swift
case missingSystemInformation
```

### `networkFailure`

``` swift
case networkFailure(: Error?)
```

### `serverRejectedRequest`

``` swift
case serverRejectedRequest(httpStatusCode: Int)
```

### `missingServerResponse`

``` swift
case missingServerResponse
```

### `invalidServerResponse`

``` swift
case invalidServerResponse(: InvalidServerResponse)
```

### `licenseKeyNotFound`

``` swift
case licenseKeyNotFound
```

### `deviceQuotaExceeded`

``` swift
case deviceQuotaExceeded
```

### `unrecognizedServerError`

``` swift
case unrecognizedServerError(rawValue: String)
```

### `licenseValidationFailure`

``` swift
case licenseValidationFailure(: LicenseValidationError)
```
