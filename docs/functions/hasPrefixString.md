[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / hasPrefixString

# Function: hasPrefixString()

> **hasPrefixString**(`s`, `prefix`): `boolean`

Defined in: [src/strings.ts:450](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L450)

HasPrefix reports whether the string s begins with prefix.

## Parameters

### s

`string`

Input string.

### prefix

`string`

Prefix to check.

## Returns

`boolean`

True if s starts with prefix.

## Example

```ts
hasPrefix("Gopher", "Go"); // true
hasPrefix("Gopher", "");   // true — empty prefix always matches
hasPrefix("Gopher", "X");  // false
hasPrefix("ab", "abc");    // false — prefix longer than s
```
