
***

# AbstractAssociativeArray

Abstract class for Associative Array (Objectified Array Class)



* Full name: `\PHPAlchemist\Abstracts\AbstractAssociativeArray`
* This class implements:
[`\PHPAlchemist\Contracts\AssociativeArrayInterface`](../Contracts/AssociativeArrayInterface.md)
* This class is an **Abstract class**



## Properties


### serializeVersion



```php
public static $serializeVersion
```



* This property is **static**.


***

### readOnly



```php
protected bool $readOnly
```






***

### position



```php
protected int $position
```






***

### data



```php
protected array $data
```






***

### fixedSize



```php
protected int $fixedSize
```






***

## Methods


### __construct



```php
public __construct(array $data = [], mixed $readOnly = false, mixed $fixedSize = null): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |
| `$readOnly` | **mixed** |  |
| `$fixedSize` | **mixed** |  |




***

### __serialize



```php
public __serialize(): array
```











***

### __unserialize



```php
public __unserialize(array $data): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |




***

### add



```php
public add(string $key, mixed $value): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |
| `$value` | **mixed** |  |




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

### count

Get a count of the elements of the array

```php
public count(): int
```











***

### delete



```php
public delete(mixed $key): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |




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

### prev

Move back to previous element

```php
public prev(): void
```









**Return Value:**

Any returned value is ignored.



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
| `$offset` | **mixed** | The offset to unset. |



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

Rewind the Iterator to the first element

```php
public rewind(): void
```









**Return Value:**

Any returned value is ignored.


**See Also:**

* https://php.net/manual/en/iterator.rewind.php - 

***

### getData



```php
public getData(): array
```











***

### setData



```php
public setData(array $data): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |




***

### getKeys

Return an array of keys

```php
public getKeys(): array
```











***

### getValues

Return an array of values

```php
public getValues(): array
```











***

### isReadOnly

Is this HashTable readOnly?

```php
public isReadOnly(): bool
```











***

### lockSize

Locks HashTable to current size

```php
public lockSize(): $this
```











***

### isFixedSize

Determine if HashTable is of a fixed size

```php
public isFixedSize(): bool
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
protected validateKey( $key): bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




***


## Inherited methods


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
