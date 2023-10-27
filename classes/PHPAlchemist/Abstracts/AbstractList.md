***

# AbstractList

Abstract class for List (Roll) Objectified array class



* Full name: `\PHPAlchemist\Abstracts\AbstractList`
* Parent class: [`\PHPAlchemist\Abstracts\AbstractIndexedArray`](AbstractIndexedArray.md)
* This class is an **Abstract class**




## Methods


### offsetUnset

Offset to unset

```php
public offsetUnset(mixed $offset): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** | &lt;p&gt;<br />The offset to unset.<br />&lt;/p&gt; |




***

### offsetset



```php
public offsetset(mixed $offset, mixed $value): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** |  |
| `$value` | **mixed** |  |




***

### rebalanceData



```php
protected rebalanceData(): void
```











***

### isList



```php
protected isList(): bool
```











***


## Inherited methods


### __construct



```php
public __construct(array $data = [], bool $strict = true): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |
| `$strict` | **bool** |  |




***

### count



```php
public count(): int
```











***

### prev



```php
public prev(): void
```











***

### implode



```php
public implode(string $glue = &#039; &#039;): \PHPAlchemist\Contracts\StringInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$glue` | **string** | default: &#039; &#039; |




***

### __serialize

Build Array from data for serialization

```php
public __serialize(): array
```











***

### __unserialize

Take Deserialized Array and populate object with that data

```php
public __unserialize(array $data): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |




***

### offsetExists

Whether a offset exists

```php
public offsetExists(mixed $offset): bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** | &lt;p&gt;<br />An offset to check for.<br />&lt;/p&gt; |


**Return Value:**

true on success or false on failure.
</p>
<p>
The return value will be casted to boolean if non-boolean was returned.


**See Also:**

* https://php.net/manual/en/arrayaccess.offsetexists.php - 

***

### offsetGet

Offset to retrieve

```php
public offsetGet(mixed $offset): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** | &lt;p&gt;<br />The offset to retrieve.<br />&lt;/p&gt; |


**Return Value:**

Can return all value types.


**See Also:**

* https://php.net/manual/en/arrayaccess.offsetget.php - 

***

### offsetSet

Offset to set

```php
public offsetSet(mixed $offset, mixed $value): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** | The offset to assign the value to. |
| `$value` | **mixed** | The value to set. |



**See Also:**

* https://php.net/manual/en/arrayaccess.offsetset.php - 

***

### offsetUnset

Offset to unset

```php
public offsetUnset(mixed $offset): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** | &lt;p&gt;<br />The offset to unset.<br />&lt;/p&gt; |



**See Also:**

* https://php.net/manual/en/arrayaccess.offsetunset.php - 

***

### current

Return the current element

```php
public current(): mixed
```









**Return Value:**

Can return any type.


**See Also:**

* https://php.net/manual/en/iterator.current.php - 

***

### next

Move forward to next element

```php
public next(): void
```









**Return Value:**

Any returned value is ignored.


**See Also:**

* https://php.net/manual/en/iterator.next.php - 

***

### key

Return the key of the current element

```php
public key(): mixed
```









**Return Value:**

scalar on success, or null on failure.


**See Also:**

* https://php.net/manual/en/iterator.key.php - 

***

### valid

Checks if current position is valid

```php
public valid(): bool
```









**Return Value:**

The return value will be casted to boolean and then evaluated.
Returns true on success or false on failure.


**See Also:**

* https://php.net/manual/en/iterator.valid.php - 

***

### rewind



```php
public rewind(): void
```











***

### getData



```php
public getData(): array
```











***

### setData



```php
public setData(array $data): \PHPAlchemist\Contracts\IndexedArrayInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |




***

### isStrict



```php
public isStrict(): bool
```











***

### validateKeys



```php
protected validateKeys(array $dataSet): bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataSet` | **array** |  |




***

### validateKey



```php
protected validateKey(mixed $key): bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |




***

### merge



```php
public merge(\PHPAlchemist\Contracts\IndexedArrayInterface|array $collection): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$collection` | **\PHPAlchemist\Contracts\IndexedArrayInterface&#124;array** |  |




***

### push



```php
public push(mixed $data): \PHPAlchemist\Contracts\IndexedArrayInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **mixed** |  |




***

### add



```php
public add(mixed $data): \PHPAlchemist\Contracts\IndexedArrayInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **mixed** |  |




***

### intersection

Find intersection of this and another collection - I would really like to explore putting this into the
CollectionInterface but for now  it's going to be a non-contracted function. I also REALLY would like to make a
strict option that allows for type matching.

```php
public intersection(\PHPAlchemist\Types\Collection $secondCollection): \PHPAlchemist\Types\Collection
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$secondCollection` | **\PHPAlchemist\Types\Collection** |  |




***

### pop



```php
public pop(): mixed
```











***

### get



```php
public get(mixed $key): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |




***

### first

Returns the first element of the collection

```php
public first(): mixed
```











***

### toRoll

Convert AbstractCollection to a AbstractList (Roll)

```php
public toRoll(\PHPAlchemist\Types\Collection $indexes = new Collection(),  $rollClass = Roll::class): \PHPAlchemist\Abstracts\AbstractList
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$indexes` | **\PHPAlchemist\Types\Collection** |  |
| `$rollClass` | **** | Default: \PHPAlchemist\Type\Roll |




***

### sumByKey

sum values in data by key

```php
public sumByKey(string|int $index): int
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **string&#124;int** |  |


**Return Value:**

result

source: http://www.php.net/manual/en/function.array-sum.php#85548



***


***
> Automatically generated on 2023-10-27
