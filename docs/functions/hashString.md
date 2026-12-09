[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / hashString

# Function: hashString()

> **hashString**(`input`, `salt?`, `size?`): `number`

Defined in: [src/hash.ts:48](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/hash.ts#L48)

Compute a simple non-cryptographic hash of a string value.

The algorithm converts the input to its ASCII-code string representation,
pads it to `size` characters using `salt`, then reduces it to a single
numeric hash via a weighted sum of character codes.

## Parameters

### input

`unknown`

The value to hash (converted to string).

### salt?

`string`

Padding string (defaults to lowercase alphabet).

### size?

`number`

Target length for the padded intermediate string (defaults to 26).

## Returns

`number`

A numeric hash value.

## Example

```ts
hashString("hello"); // deterministic numeric result
hashString("hello", "xyz", 10);
```
