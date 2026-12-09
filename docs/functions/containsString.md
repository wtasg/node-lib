[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / containsString

# Function: containsString()

> **containsString**(`s`, `substr`): `boolean`

Defined in: [src/strings.ts:168](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L168)

Contains reports whether substr is within s.

## Parameters

### s

`string`

Input string.

### substr

`string`

Substring to search for.

## Returns

`boolean`

True if substr is found in s.

## Example

```ts
contains("seafood", "foo"); // true
contains("seafood", "bar"); // false
contains("foo", "foobar");  // false — substr longer than s
contains("", "");           // true
```
