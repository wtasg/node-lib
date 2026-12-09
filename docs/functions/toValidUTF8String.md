[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / toValidUTF8String

# Function: toValidUTF8String()

> **toValidUTF8String**(`s`, `replacement`): `string`

Defined in: [src/strings.ts:1020](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1020)

ToValidUTF8 returns a copy of the string s with each run of invalid UTF-16
code units (lone surrogates) replaced by the replacement string, which may
be empty.

## Parameters

### s

`string`

Input string.

### replacement

`string`

Replacement string for invalid sequences.

## Returns

`string`

String with invalid sequences replaced.
