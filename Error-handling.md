# Errors

Errors and exceptions that occur in EndPoints will change the response
status form 200 OK to 500 Internal Server Error. 

Example

```php
class Calculator {

    public function divide($number1, $number2) {
        return $number1/number2;
    }
}
```
For example if you pass wrong parameters to divide endpoint, e.g. number2 as 0. 

```json
{
    "number1": 1,
    "number2": 0
}
```

Division by zero error will be raised and status will change to 500 Internal Server Error and html error description will be sent.

If your browser accepts only application/json content or your EndPoint defines response as json then json serialized exception will be sent instead of html error page. 

Some errors may change status to different statuses. For example passing wrong EndPoint class or method will result in status 404 Not Found being sent. 

## Custom error handling

You can create your own error handler. In order to do so pass class that implements AtomPie\Boundary\System\IHandleException interface to FrameworkConfig. Configure framework in index file. After bootstrapping you will not be able to change FrameworkConfig object.

Example

```php
class MyErrorRender implements \AtomPie\Boundary\System\IHandleException  {

    public function handleException(\Exception $exception, \AtomPie\Web\Boundary\IRecognizeMediaType $contentType)
    {
        // TODO: Implement handleException() method.
    }
} 

$config = new FrameworkConfig(
    realpath(__DIR__ . '/../EndPoints'),
    "Main"
);
$config->setErrorRenderer(new MyErrorRender());

// The rest of your index.php file
```

Notice that handleException method takes 2 parameters. Exception and ContentType. Exception holds the information on error. This is the content for your error page. Whereas ContentType you will need to find what type of response your code should return. Remember to return json encoded exceptions if your client accepts only json content or the endpoint it set to response as json.

 

