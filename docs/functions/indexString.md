[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / indexString

# Function: indexString()

> **indexString**(`s`, `substr`): `number`

Defined in: [src/strings.ts:483](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L483)

Index returns the index of the first instance of substr in s,
or -1 if substr is not present in s.

## Parameters

### s

`string`

Input string.

### substr

`string`

Substring to find.

## Returns

`number`

Index of first occurrence, or -1.

## Example

```ts
index("chicken", "ken"); // 4
index("chicken", "dmr"); // -1
index("foo", "foobar");  // -1 — substr longer than s
index("", "");           // 0
```
