***

# AbstractString

Abstract class for String



* Full name: `\PHPAlchemist\Abstracts\AbstractString`
* This class implements:
[`\PHPAlchemist\Contracts\StringInterface`](../Contracts/StringInterface.md)
* This class is an **Abstract class**


## Constants

| Constant | Visibility | Type | Value |
|:---------|:-----------|:-----|:------|
|`BEGINNING_OF_STRING_POSITION`|public| |0|

## Properties


### value



```php
protected $value
```






***

## Methods


### __construct



```php
public __construct(mixed $value = null): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** |  |




***

### __toString



```php
public __toString(): string
```











***

### getValue

Get value of String object0

```php
public getValue(): string
```











***

### setValue



```php
public setValue(mixed $value): \PHPAlchemist\Contracts\StringInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** |  |




***

### contains



```php
public contains(mixed $needle, bool $caseInsensitive = false): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$needle` | **mixed** |  |
| `$caseInsensitive` | **bool** |  |




***

### endsWith



```php
public endsWith(mixed $needle): bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$needle` | **mixed** |  |




***

### equals



```php
public equals(string|\PHPAlchemist\Contracts\StringInterface $comparitive): bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$comparitive` | **string&#124;\PHPAlchemist\Contracts\StringInterface** |  |




***

### hasValue

Determine if string has value

```php
public hasValue(): bool
```











***

### indexOf



```php
public indexOf(string $needle, int $startIndex): false|int
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$needle` | **string** |  |
| `$startIndex` | **int** |  |




***

### insert



```php
public insert(string $insertion, int $offset): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$insertion` | **string** |  |
| `$offset` | **int** |  |




***

### isNullOrEmpty



```php
public isNullOrEmpty(): bool
```











***

### lastIndexOf



```php
public lastIndexOf(string $needle, int $startIndex): int|false
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$needle` | **string** |  |
| `$startIndex` | **int** |  |




***

### length



```php
public length(): int
```











***

### lower

Convert string to lower case

```php
public lower(): string
```











***

### padBoth



```php
public padBoth(int $length, string $padValue = &#039; &#039;): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$length` | **int** |  |
| `$padValue` | **string** |  |




***

### padLeft



```php
public padLeft(int $length, string $padValue = &#039; &#039;): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$length` | **int** |  |
| `$padValue` | **string** |  |




***

### padRight



```php
public padRight(int $length, string $padValue = &#039; &#039;): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$length` | **int** |  |
| `$padValue` | **string** |  |




***

### remove



```php
public remove(int $offset, int $length): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **int** |  |
| `$length` | **int** |  |




***

### splitOn

Convenience function for explode

```php
public splitOn( $delimiter = &#039;&#039;,  $limit = PHP_INT_MAX): \PHPAlchemist\Contracts\IndexedArrayInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$delimiter` | **** |  |
| `$limit` | **** |  |




***

### splitAt



```php
public splitAt(int $position): \PHPAlchemist\Contracts\IndexedArrayInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$position` | **int** |  |




***

### explode

Explode to  CollectionInterface object

```php
public explode(mixed $delimiter = &#039;&#039;, mixed $limit = PHP_INT_MAX): \PHPAlchemist\Contracts\IndexedArrayInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$delimiter` | **mixed** |  |
| `$limit` | **mixed** |  |




***

### startsWith



```php
public startsWith(mixed $needle): bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$needle` | **mixed** |  |




***

### substring



```php
public substring(int $offset, ?int $length = null): \PHPAlchemist\Contracts\StringInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **int** |  |
| `$length` | **?int** |  |




***

### upper

Convert string to UPPER CASE

```php
public upper(): string
```











***

### replace



```php
public replace(string|array $needle, string|array $replacement): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$needle` | **string&#124;array** |  |
| `$replacement` | **string&#124;array** |  |




***


***
> Automatically generated on 2023-10-27
