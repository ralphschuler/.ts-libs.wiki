# Class: URLSearchParams

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).URLSearchParams

The `URLSearchParams` API provides read and write access to the query of a`URL`. The `URLSearchParams` class can also be used standalone with one of the
four following constructors.
The `URLSearchParams` class is also available on the global object.

The WHATWG `URLSearchParams` interface and the `querystring` module have
similar purpose, but the purpose of the `querystring` module is more
general, as it allows the customization of delimiter characters (`&#x26;` and `=`).
On the other hand, this API is designed purely for URL query strings.

```js
const myURL = new URL('https://example.org/?abc=123');
console.log(myURL.searchParams.get('abc'));
// Prints 123

myURL.searchParams.append('abc', 'xyz');
console.log(myURL.href);
// Prints https://example.org/?abc=123&#x26;abc=xyz

myURL.searchParams.delete('abc');
myURL.searchParams.set('a', 'b');
console.log(myURL.href);
// Prints https://example.org/?a=b

const newSearchParams = new URLSearchParams(myURL.searchParams);
// The above is equivalent to
// const newSearchParams = new URLSearchParams(myURL.search);

newSearchParams.append('a', 'c');
console.log(myURL.href);
// Prints https://example.org/?a=b
console.log(newSearchParams.toString());
// Prints a=b&#x26;a=c

// newSearchParams.toString() is implicitly called
myURL.search = newSearchParams;
console.log(myURL.href);
// Prints https://example.org/?a=b&#x26;a=c
newSearchParams.delete('a');
console.log(myURL.href);
// Prints https://example.org/?a=b&#x26;a=c
```

**`Since`**

v7.5.0, v6.13.0

## Implements

- [`Iterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable)\<[`string`, `string`]\>

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#constructor)

### Properties

- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#size)

### Methods

- [[iterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#%5Biterator%5D)
- [append](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#append)
- [delete](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#delete)
- [entries](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#entries)
- [forEach](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#foreach)
- [get](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#get)
- [getAll](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#getall)
- [has](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#has)
- [keys](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#keys)
- [set](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#set)
- [sort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#sort)
- [toString](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#tostring)
- [values](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams#values)

## Constructors

### constructor

• **new URLSearchParams**(`init?`): [`URLSearchParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams)

#### Parameters

| Name | Type |
| :------ | :------ |
| `init?` | `string` \| [`URLSearchParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `string` \| readonly `string`[]\> \| readonly [`string`, `string`][] \| [`Iterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable)\<[`string`, `string`]\> |

#### Returns

[`URLSearchParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams)

#### Defined in

node_modules/@types/node/url.d.ts:763

## Properties

### size

• `Readonly` **size**: `number`

The total number of parameter entries.

**`Since`**

v19.8.0

#### Defined in

node_modules/@types/node/url.d.ts:867

## Methods

### [iterator]

▸ **[iterator]**(): [`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<[`string`, `string`]\>

#### Returns

[`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<[`string`, `string`]\>

#### Implementation of

[Iterable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable).[[iterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable#%5Biterator%5D)

#### Defined in

node_modules/@types/node/url.d.ts:893

___

### append

▸ **append**(`name`, `value`): `void`

Append a new name-value pair to the query string.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `value` | `string` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/url.d.ts:774

___

### delete

▸ **delete**(`name`, `value?`): `void`

If `value` is provided, removes all name-value pairs
where name is `name` and value is `value`..

If `value` is not provided, removes all name-value pairs whose name is `name`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `value?` | `string` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/url.d.ts:781

___

### entries

▸ **entries**(): [`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<[`string`, `string`]\>

Returns an ES6 `Iterator` over each of the name-value pairs in the query.
Each item of the iterator is a JavaScript `Array`. The first item of the `Array`is the `name`, the second item of the `Array` is the `value`.

Alias for `urlSearchParams[@@iterator]()`.

#### Returns

[`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<[`string`, `string`]\>

#### Defined in

node_modules/@types/node/url.d.ts:788

___

### forEach

▸ **forEach**\<`TThis`\>(`callback`, `thisArg?`): `void`

Iterates over each name-value pair in the query and invokes the given function.

```js
const myURL = new URL('https://example.org/?a=b&#x26;c=d');
myURL.searchParams.forEach((value, name, searchParams) => {
  console.log(name, value, myURL.searchParams === searchParams);
});
// Prints:
//   a b true
//   c d true
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TThis` | [`URLSearchParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | (`this`: `TThis`, `value`: `string`, `name`: `string`, `searchParams`: [`URLSearchParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URLSearchParams)) => `void` | - |
| `thisArg?` | `TThis` | To be used as `this` value for when `fn` is called |

#### Returns

`void`

#### Defined in

node_modules/@types/node/url.d.ts:804

___

### get

▸ **get**(`name`): ``null`` \| `string`

Returns the value of the first name-value pair whose name is `name`. If there
are no such pairs, `null` is returned.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| `string`

or `null` if there is no name-value pair with the given `name`.

#### Defined in

node_modules/@types/node/url.d.ts:813

___

### getAll

▸ **getAll**(`name`): `string`[]

Returns the values of all name-value pairs whose name is `name`. If there are
no such pairs, an empty array is returned.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`string`[]

#### Defined in

node_modules/@types/node/url.d.ts:818

___

### has

▸ **has**(`name`, `value?`): `boolean`

Checks if the `URLSearchParams` object contains key-value pair(s) based on`name` and an optional `value` argument.

If `value` is provided, returns `true` when name-value pair with
same `name` and `value` exists.

If `value` is not provided, returns `true` if there is at least one name-value
pair whose name is `name`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `value?` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/@types/node/url.d.ts:828

___

### keys

▸ **keys**(): [`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<`string`\>

Returns an ES6 `Iterator` over the names of each name-value pair.

```js
const params = new URLSearchParams('foo=bar&#x26;foo=baz');
for (const name of params.keys()) {
  console.log(name);
}
// Prints:
//   foo
//   foo
```

#### Returns

[`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<`string`\>

#### Defined in

node_modules/@types/node/url.d.ts:842

___

### set

▸ **set**(`name`, `value`): `void`

Sets the value in the `URLSearchParams` object associated with `name` to`value`. If there are any pre-existing name-value pairs whose names are `name`,
set the first such pair's value to `value` and remove all others. If not,
append the name-value pair to the query string.

```js
const params = new URLSearchParams();
params.append('foo', 'bar');
params.append('foo', 'baz');
params.append('abc', 'def');
console.log(params.toString());
// Prints foo=bar&#x26;foo=baz&#x26;abc=def

params.set('foo', 'def');
params.set('xyz', 'opq');
console.log(params.toString());
// Prints foo=def&#x26;abc=def&#x26;xyz=opq
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `value` | `string` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/url.d.ts:862

___

### sort

▸ **sort**(): `void`

Sort all existing name-value pairs in-place by their names. Sorting is done
with a [stable sorting algorithm](https://en.wikipedia.org/wiki/Sorting_algorithm#Stability), so relative order between name-value pairs
with the same name is preserved.

This method can be used, in particular, to increase cache hits.

```js
const params = new URLSearchParams('query[]=abc&#x26;type=search&#x26;query[]=123');
params.sort();
console.log(params.toString());
// Prints query%5B%5D=abc&#x26;query%5B%5D=123&#x26;type=search
```

#### Returns

`void`

**`Since`**

v7.7.0, v6.13.0

#### Defined in

node_modules/@types/node/url.d.ts:883

___

### toString

▸ **toString**(): `string`

Returns the search parameters serialized as a string, with characters
percent-encoded where necessary.

#### Returns

`string`

#### Defined in

node_modules/@types/node/url.d.ts:888

___

### values

▸ **values**(): [`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<`string`\>

Returns an ES6 `Iterator` over the values of each name-value pair.

#### Returns

[`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<`string`\>

#### Defined in

node_modules/@types/node/url.d.ts:892
