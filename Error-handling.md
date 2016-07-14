# Errors

Errors and exceptions that occur in EndPoints will change the response
status form 200 OK to 500 Internal Server Error. 

Example

```php
class Calculator {
    /**
     * @EndPoint(ContentType="application/json")
     */
    public function divide($number1, $number2) {
        return $number1/number2;
    }
}
```
For example if you pass wrong parameters to divide endpoint, e.g. number2 as 0. Division by zero error will be raised and status will change to 500 Internal Server Error and html error description will be sent.
Above example defines response as application/json so json serialized exception will be sent instead of html error page. 

```json
{
    "number1": 1,
    "number2": 0
}
```

Some errors may change status to different statuses. For example passing wrong EndPoint class or method will result in status 404 Not Found being sent. 

