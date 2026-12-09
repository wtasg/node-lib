[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / repeatString

# Function: repeatString()

> **repeatString**(`s`, `n`): `string`

Defined in: [src/strings.ts:691](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L691)

Repeat returns a new string consisting of count copies of the string s.

## Parameters

### s

`string`

String to repeat.

### n

`number`

## Returns

`string`

Repeated string.

## Throws

If count is negative.

## Example

```ts
repeat("na", 4); // "nananana"
repeat("na", 0); // ""
repeat("x", -1); // throws RangeError
```
