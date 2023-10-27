***

# MagicGetSetTrait

Adds the capability to have getters and setters for class members so that a property on a class such as `status` would
magically gain `setStatus($argument)` and `getStatus()`



* Full name: `\PHPAlchemist\Traits\MagicGetSetTrait`




## Methods


### __call

Magic

```php
public __call(string $method, array $arguments): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | **string** |  |
| `$arguments` | **array** |  |




***

### getMethodVerb

Get the verb from the method name being called.

```php
protected getMethodVerb( $method,  $position = self::STRING_POSITION_THREE): string
```

e.g. [get]Data(), [set]Name(), [is]Active()






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | **** |  |
| `$position` | **** |  |




***

***
> Automatically generated on 2023-10-27

