[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / titleString

# ~~Function: titleString()~~

> **titleString**(`s`): `string`

Defined in: [src/strings.ts:913](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L913)

Title returns a copy of the string s with all Unicode letters that begin words
mapped to their Unicode title case.

## Parameters

### s

`string`

Input string.

## Returns

`string`

Title-cased string.

## Deprecated

Use cases/runes packages or golang.org/x/text/cases for proper title casing.
