[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / compareString

# Function: compareString()

> **compareString**(`a`, `b`): `number`

Defined in: [src/strings.ts:150](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L150)

Compare returns an integer comparing two strings lexicographically.
The result will be 0 if a === b, -1 if a < b, and +1 if a > b.

## Parameters

### a

`string`

First string.

### b

`string`

Second string.

## Returns

`number`

-1, 0, or 1.

## Example

```ts
compare("a", "b"); // -1
compare("b", "a"); // 1
compare("a", "a"); // 0
```
