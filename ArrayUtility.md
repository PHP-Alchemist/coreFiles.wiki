***

# ArrayUtility





* Full name: `\PHPAlchemist\Utilities\ArrayUtility`




## Methods


### isMulti

Takes an array test to see if it is multi-dimensional.

```php
public static isMulti(array $array): bool
```

Great for use before using array_diff
example:
$x = arary(1, array(2,3,4), 5, 6);
$y = arary(1, array(7,8), 5, 6);
$z = arary(1, 'Array', 5, 6);

empty(array_diff($x, $y)); // returns true
empty(array_diff($y, $z)); // returns true

array_diff() does a toString() on every entity in the array so multi-dim arrays return the string "Array"
thanks to @epochblue for that find

* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$array` | **array** |  |




***

### sumByKey

sum values in data by key

```php
public static sumByKey(array $array, mixed $index = null): int
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$array` | **array** |  |
| `$index` | **mixed** |  |


**Return Value:**

result

source: http://www.php.net/manual/en/function.array-sum.php#85548



***


***
> Automatically generated on 2023-10-27
