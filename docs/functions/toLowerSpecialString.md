[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / toLowerSpecialString

# Function: toLowerSpecialString()

> **toLowerSpecialString**(`c`, `s`): `string`

Defined in: [src/strings.ts:935](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L935)

ToLowerSpecial returns a copy of the string s with all Unicode letters mapped
to their lower case using the rules of the special case c (locale).

## Parameters

### c

`string`

Locale identifier (e.g. "tr", "az").

### s

`string`

Input string.

## Returns

`string`

Locale-lower-cased string.
