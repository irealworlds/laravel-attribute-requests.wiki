One of the advantages of defining requests this ways it that it is easier to define validation rules for properties.
There are two ways validation rules are applied to properties: implicitly and explicitly.

## Implicit Rules
Apart from helping IDEs provide hints, another advantage of using typed properties for request parameters is that it contains information about what you are expecting inherently.
This package automatically looks at the properties you define and infers validation rules that should be applied to the fields (for example, a string property will have the string validation rule applied to it).

The first thing that is checked is whether the property is nullable.
If it is not, then the `required` rule is applied.
If it is, the `nullable` rule is applied instead.

Below is a list of rules that are inferred from the request property types:
| Rule | Types |
| -------- | ------- |
| boolean | `bool` |
| string | `string` |
| numeric | `int`, `float` |
| date | Anything that implements `DateTimeInterface` |
| file | Anything that extends `SplFileInfo` |
| array | `array`, `iterable`, `object`, all types that are iterable and all classes that have no required constructor parameters |
| Enum | All backed enums |

## Explicit Rules
Rules can be applied to request properties explicitly, by decorating them with the ```#[ValidateRule]``` attribute.
For example:
```php
    #[ValidateRule(new In([1, 2, 3, 4]))]
    public int $property1;

    #[ValidateRule('min:0')]
    #[ValidateRule('required')]
    public string $property2;
```
All [available validation rules](https://laravel.com/docs/10.x/validation#available-validation-rules), as well as custom validation rules are supported, both being passed as strings or as instances of rules.

## Other scenarios
While attributes should cover most use cases, you may face a case where you absolutely depend on the way rules were provided before.

In this case, seeing as the new `Request` class is only a child of `Illuminate\Http\Request`, you can always go ahead and change the rule behaviour by overriding `rules()`, just like you would in a normal request.

## Nesting
Another advantage of this approach is that rules can also be added automatically for nested properties.
For example:
```php
class Point
{
    public float $x;
    public float $y;
}

class Position {
    public Point $x;
}

class AddressStoreRequest extends Request {
    public Position $position;
}
```
In this example, applied rules look something like:
```php
[
    'position' => ['required', 'array'],
    'position.x' => ['required', 'numeric'],
    'position.y' => ['required', 'numeric'],
]
```

However, an issue can appear when doing something that could result in infinite nesting, like:
```php
class NestableObject
{
    public NestableObject|null $nestableObject;
}
```
In this case, rules will only go up to the configured `nested_validation_depth`, which can be changed in the configuration file.