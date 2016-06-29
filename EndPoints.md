# Plain PHP objects as EndPoints

AtomPie do not require to extend any class to expose you method to the Web.
Write your code as Plain PHP Object, see example below: 

```php
class Calculator {
   public function divide($number1, $number2) {
       return $number1 / $number2;
   }
}
```

Now annotate the method with @EndPoint and you are ready to go.

```php
class Calculator {
    /**
     * @EndPoint()
     */
    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

Type http://your.server/Calculator.divide?numbre1=1&number2=2 and you'll
get 0.5 as a result.

## Json response ###

How about making it an API EndPoint and post data as JSON. 
Add attribute to @EndPoint annotation ContentType="application/json". 
If you would like to limit request to POST type Method="POST": 

Example. 

```php
class Calculator {
    /**
     * @EndPoint(Method="POST", ContentType="application/json")
     */
    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

Posting to http://your.server/Calculator.divide

```
{
    "number1": 1,
    "number2": 2
}
```

will result as 0.5 in a json response (STATUS: 200 OK).

## Client request handling ###

### Request parameters ###

Passing request params to the endpoint is as easy as defining endpoint parameters.
Parameter should not be type hint. Parameter name must be the same as 
request parameter.

### Request headers ###

Headers can be handled by injecting request object. To do so type hint your
endpoint variable with interface IHaveHeaders, e.g.

```php
use AtomPie\Web\Boundary\IHaveHeaders;

class Calculator {
    /**
     * @EndPoint(Method="POST", ContentType="application/json")
     */
    public function divide($number1, $number2, IHaveHeaders $requestHeaders) {
        $header = $requestHeaders->getHeader('Accept');
        return $header->getValue();
    }
}
```

To read more about dependency injection such as IHaveHeaders objects
read [dependency injection section](DependencyInjection)

Some frequent functionality can be used by annotating the endpoint. 
For example if you want to be sure that client (e.g. browser) accepts 
json content annotate method with @Client.

```php
class Calculator {
    /**
     * @Client(Accept="application/json")
     * @EndPoint(Method="POST", ContentType="application/json")
     */
    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

### Errors ###

Errors and exceptions that occur in EndPoints will change the response
status form 200 OK to 500 Internal Server Error. 

For example if you pass wrong parameters to divide endpoint, e.g. number2 
as 0. Division by zero error will be raised and status will change to 
500 Internal Server Error. and json serialized exception will be sent. 

```json
{
    "number1": 1,
    "number2": 0
}
```

Some errors may change status to different statuses. For example passing
wrong EndPoint class or method will result in status 404 Not Found being 
sent. 

