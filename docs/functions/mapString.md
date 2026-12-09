[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / mapString

# Function: mapString()

> **mapString**(`mapping`, `s`): `string`

Defined in: [src/strings.ts:667](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L667)

Map returns a copy of the string s with all its characters modified
according to the mapping function. If mapping returns a negative value,
the character is dropped from the string with no replacement.

## Parameters

### mapping

(`_r`) => `number`

Maps each code point to a new code point.

### s

`string`

Input string.

## Returns

`string`

Mapped string.
