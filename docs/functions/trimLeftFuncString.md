[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / trimLeftFuncString

# Function: trimLeftFuncString()

> **trimLeftFuncString**(`s`, `f`): `string`

Defined in: [src/strings.ts:1092](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1092)

TrimLeftFunc returns a slice of the string s with all leading Unicode code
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

Left-trimmed string.
