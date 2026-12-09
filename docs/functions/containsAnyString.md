[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / containsAnyString

# Function: containsAnyString()

> **containsAnyString**(`s`, `chars`): `boolean`

Defined in: [src/strings.ts:183](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L183)

ContainsAny reports whether any Unicode code points in chars are within s.

## Parameters

### s

`string`

Input string.

### chars

`string`

String of characters to search for.

## Returns

`boolean`

True if any character in chars is found in s.

## Example

```ts
containsAny("failure", "u & i"); // true
containsAny("foo", "");          // false — empty chars always returns false
containsAny("team", "i");        // false
```
