[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / repeatString

# Function: repeatString()

> **repeatString**(`s`, `n`): `string`

Defined in: [src/strings.ts:689](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/strings.ts#L689)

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
