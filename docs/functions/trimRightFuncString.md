[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / trimRightFuncString

# Function: trimRightFuncString()

> **trimRightFuncString**(`s`, `f`): `string`

Defined in: [src/strings.ts:1148](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1148)

TrimRightFunc returns a slice of the string s with all trailing Unicode code
points c satisfying f(c) removed.

## Parameters

### s

`string`

Input string.

### f

(`_ch`) => `boolean`

Predicate function.

## Returns

`string`

Right-trimmed string.
