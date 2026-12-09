[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / splitNString

# Function: splitNString()

> **splitNString**(`s`, `sep`, `n`): `string`[]

Defined in: [src/strings.ts:790](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L790)

SplitN slices s into substrings separated by sep and returns a slice of
the substrings between those separators.
The count determines the number of substrings to return:
  - n > 0: at most n substrings; the last substring will be the unsplit remainder.
  - n == 0: nil (empty slice)
  - n < 0: all substrings

## Parameters

### s

`string`

Input string.

### sep

`string`

Separator string.

### n

`number`

Maximum number of substrings.

## Returns

`string`[]

Array of substrings.
