By default, the name used when looking for values in the request body is the name of the property you define in the request class.

However, this can be changed by decorating a property with the `#[RequestPropertyName]` attribute.
For example:
```php
class MyClass extends Request
{
    #[RequestPropertyName('created_at')]
    public Carbon $createdAt;
}
```