***

# AbstractKeyValuePair

Abstract class for KeyValue Pair



* Full name: `\PHPAlchemist\Abstracts\AbstractKeyValuePair`
* This class implements:
[`\PHPAlchemist\Contracts\KeyValuePairInterface`](../Contracts/KeyValuePairInterface.md)
* This class is an **Abstract class**



## Properties


### serializeVersion



```php
public static $serializeVersion
```



* This property is **static**.


***

### position



```php
protected int $position
```






***

### keys



```php
protected array $keys
```






***

### values



```php
protected array $values
```






***

## Methods


### __construct



```php
public __construct(mixed $data = []): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **mixed** |  |




***

### add



```php
public add(mixed $key, mixed $value): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |
| `$value` | **mixed** |  |




***

### set



```php
public set(mixed $key, mixed $value): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **mixed** |  |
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

### getKeys



```php
public getKeys(): array
```











***

### getValues



```php
public getValues(): array
```











***

### count



```php
public count(): int
```











***

### rewind



```php
public rewind(): void
```











***

### valid



```php
public valid(): bool
```











***

### key



```php
public key(): mixed
```











***

### next



```php
public next(): void
```











***

### prev

Move forward to previous element

```php
public prev(): void
```









**Return Value:**

Any returned value is ignored.



***

### current



```php
public current(): mixed
```











***

### offsetUnset



```php
public offsetUnset(mixed $offset): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** |  |




***

### offsetSet

Offset to set

```php
public offsetSet(mixed $offset, mixed $value): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** | &lt;p&gt;<br />The offset to assign the value to.<br />&lt;/p&gt; |
| `$value` | **mixed** | &lt;p&gt;<br />The value to set.<br />&lt;/p&gt; |



**See Also:**

* https://php.net/manual/en/arrayaccess.offsetset.php - 

***

### getData

Get raw data in PHP Array

```php
public getData(): array
```











***

### setData



```php
public setData(array $data): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |




***

### offsetGet



```php
public offsetGet(mixed $offset): bool|mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** |  |




***

### offsetExists



```php
public offsetExists(mixed $offset): bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **mixed** |  |




***

### getOffsetPosition



```php
protected getOffsetPosition( $offset): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **** |  |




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


***
> Automatically generated on 2023-10-27
