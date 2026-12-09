[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / trimPrefixString

# Function: trimPrefixString()

> **trimPrefixString**(`s`, `prefix`): `string`

Defined in: [src/strings.ts:1114](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1114)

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
