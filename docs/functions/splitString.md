[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / splitString

# Function: splitString()

> **splitString**(`s`, `sep`): `string`[]

Defined in: [src/strings.ts:773](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L773)

Split slices s into all substrings separated by sep and returns a slice of
the substrings between those separators.
If sep is empty, Split splits after each UTF-8 sequence.
If both s and sep are empty, Split returns an empty slice.

## Parameters

### s

`string`

Input string.

### sep

`string`

Separator string.

## Returns

`string`[]

Array of substrings.
