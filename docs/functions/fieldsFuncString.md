[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / fieldsFuncString

# Function: fieldsFuncString()

> **fieldsFuncString**(`s`, `f`): `string`[]

Defined in: [src/strings.ts:371](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L371)

FieldsFunc splits the string s at each run of code points c satisfying f(c)
and returns an array of slices of s.

## Parameters

### s

`string`

Input string.

### f

(`_ch`) => `boolean`

Predicate; split at runs of characters satisfying f.

## Returns

`string`[]

Array of fields.
