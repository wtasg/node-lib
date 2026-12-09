[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / toTitleSpecialString

# Function: toTitleSpecialString()

> **toTitleSpecialString**(`c`, `s`): `string`

Defined in: [src/strings.ts:980](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L980)

ToTitleSpecial returns a copy of the string s with all Unicode letters mapped
to their Unicode title case, giving priority to the special casing rules in c.

## Parameters

### c

`string`

Locale identifier (e.g. "tr", "az").

### s

`string`

Input string.

## Returns

`string`

Locale title-cased string.
