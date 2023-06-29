The library will do its best to try to figure out what type of variable you are expecting and provide it for you.
However, you may want to register a custom mapping between the request input and the class property.

This can be done by creating a new **request property mapper**.
These mappers are really just classes that implement the `IRequestPropertyMapper` contract.

For example, this is the default implementation of the `CarbonRequestPropertyMapper`:
```php
<?php
namespace Ireal\AttributeRequests\Mappers;

use Carbon\Carbon;
use Ireal\AttributeRequests\Contracts\IRequestPropertyMapper;
use ReflectionType;

/**
 * @implements IRequestPropertyMapper<Carbon>
 */
readonly class CarbonRequestPropertyMapper implements IRequestPropertyMapper
{
    /**
     * @inheritDoc
     */
    public function map(mixed $input, ReflectionType|null $type): Carbon
    {
        return Carbon::parse($input);
    }
}
```

After you define a custom mapper, you can associate it to request properties by using the `RequestPropertyMapper` attribute:
```php
class CustomRequest extends Request
{
    #[RequestPropertyMapper(MyPropertyMapper::class)]
    public $myProperty;
}
```

### Mapper reference
Here is a list of default mapper implementations and types they are implicitly applied to:

| Mapper | Types | Notes |
| -------- | ------- | ------- |
| `BooleanRequestPropertyMapper` | `bool` |
| `CarbonRequestPropertyMapper` | `Carbon` | 
| `DateTimeRequestPropertyMapper` | Anything that implements `DateTimeInterface` apart from `Carbon` |
| `CollectionRequestPropertyMapper`| `Illuminate\Support\Collection` |
| `BackedEnumRequestPropertyMapper` | All backed enums |
| `StandardObjectRequestPropertyMapper` | `object` |
| `ComplexObjectRequestPropertyMapper` | Classes that have no required constructor parameters | 
| `DirectRequestPropertyMapper` | Any other cases | This mapper directly assigns the received value without any manipulations

### Scaffolding
In order to create a new request mapper, you can either create the class directly, or you can use the new generator command included in this package:
```sh
php artisan make:request-mapper <mapper-name>
```