# TrialLicense

``` swift
public struct TrialLicense
```

## Properties

### `expirationDate`

``` swift
let expirationDate: Date
```

### `extraInfo`

Arbitrary information that the activation server can attach to the license and
that the application can use to implement its software licensing model.

``` swift
let extraInfo: Data
```

## Methods

### `isExpired()`

``` swift
public func isExpired() -> Bool
```
