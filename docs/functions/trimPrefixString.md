[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / trimPrefixString

# Function: trimPrefixString()

> **trimPrefixString**(`s`, `prefix`): `string`

Defined in: [src/strings.ts:1112](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/strings.ts#L1112)

TrimPrefix returns s without the provided leading prefix string.
If s doesn't start with prefix, s is returned unchanged.

## Parameters

### s

`string`

Input string.

### prefix

`string`

Prefix to remove.

## Returns

`string`

String without the prefix.

## Example

```ts
trimPrefix("Goodbye, world!", "Goodbye, "); // "world!"
trimPrefix("Hello, world!", "Goodbye, ");   // "Hello, world!" — prefix not found
trimPrefix("ab", "abc");                    // "ab" — prefix longer than s
trimPrefix("", "abc");                      // "" — empty string
```
