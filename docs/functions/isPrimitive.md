[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / isPrimitive

# Function: isPrimitive()

> **isPrimitive**(`val`): `boolean`

Defined in: [src/primitive.ts:22](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/primitive.ts#L22)

Check whether a value is a JavaScript primitive
(`null`, `boolean`, `number`, `string`, `symbol`, `bigint`, or `undefined`).

## Parameters

### val

`unknown`

The value to test.

## Returns

`boolean`

`true` when `val` is a primitive.

## Example

```ts
isPrimitive(42);        // true
isPrimitive("hello");   // true
isPrimitive({});         // false
isPrimitive(null);       // true
```
