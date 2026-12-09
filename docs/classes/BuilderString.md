[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / BuilderString

# Class: BuilderString

Defined in: [src/strings.ts:1203](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1203)

Builder is used to efficiently build a string using Write methods.
It minimizes memory copying.
The zero value is ready to use. Do not copy a non-zero Builder.

## Example

```ts
const b = new Builder();
b.writeString("hello");
b.writeString(", world");
console.log(b.string()); // "hello, world"
```

## Constructors

### Constructor

> **new BuilderString**(): `Builder`

#### Returns

`Builder`

## Methods

### cap()

> **cap**(): `number`

Defined in: [src/strings.ts:1214](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1214)

Cap returns the capacity of the builder's underlying byte slice.
It is the total space allocated for the string being built and includes
any bytes already written.

#### Returns

`number`

Current capacity (equals current length in this implementation).

***

### grow()

> **grow**(`_n`): `void`

Defined in: [src/strings.ts:1225](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1225)

Grow grows the builder's capacity, if necessary, to guarantee space for
another n bytes. After Grow(n), at least n bytes can be written to the
builder without another allocation.

#### Parameters

##### \_n

`number`

Number of bytes to ensure capacity for.

#### Returns

`void`

***

### len()

> **len**(): `number`

Defined in: [src/strings.ts:1234](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1234)

Len returns the number of accumulated bytes (UTF-16 code units).

#### Returns

`number`

Number of bytes written so far.

***

### reset()

> **reset**(): `void`

Defined in: [src/strings.ts:1241](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1241)

Reset resets the builder to be empty.

#### Returns

`void`

***

### string()

> **string**(): `string`

Defined in: [src/strings.ts:1251](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1251)

String returns the accumulated string.

#### Returns

`string`

The built string.

***

### write()

> **write**(`p`): `number`

Defined in: [src/strings.ts:1262](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1262)

Write appends the contents of p to the builder's buffer.
Write always returns len(p), nil.

#### Parameters

##### p

`Uint8Array`

Bytes to write (decoded from UTF-8).

#### Returns

`number`

Number of bytes written.

***

### writeByte()

> **writeByte**(`c`): `void`

Defined in: [src/strings.ts:1275](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1275)

WriteByte appends the byte c to the builder's buffer.
The returned error is always nil.

#### Parameters

##### c

`number`

Byte value (0–255) to write.

#### Returns

`void`

***

### writeRune()

> **writeRune**(`r`): `number`

Defined in: [src/strings.ts:1288](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1288)

WriteRune appends the UTF-8 encoding of Unicode code point r to the builder's buffer.
It returns the length added and a nil error.

#### Parameters

##### r

`number`

Unicode code point to write.

#### Returns

`number`

Number of UTF-16 code units added.

***

### writeString()

> **writeString**(`s`): `number`

Defined in: [src/strings.ts:1302](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1302)

WriteString appends the contents of s to the builder's buffer.
It returns the length of s and a nil error.

#### Parameters

##### s

`string`

String to write.

#### Returns

`number`

Number of characters written.
