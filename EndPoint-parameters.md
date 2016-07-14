# EndPoint parameters

# Request parameters

Passing request params to the endpoint is as easy as defining method parameters.
Parameter should not be type hint. Parameter name must be the same as 
request parameter name.

```php
use AtomPie\Web\Boundary\IHaveHeaders;

class Calculator {
    /**
     * @EndPoint(ContentType="application/json")
     */
    public function divide($number1, $number2) {
        return $number1/number2;
    }
}
```

Type Calculator.divide?number1=2&nubmer1=4 into browser to pass parameters to EndPoint.

# Optional parameters

Optional parameters are defined as nullable. There is an example that shows how to define optional parameter name. 

```php
use AtomPie\Web\Boundary\IHaveHeaders;

class Hello {
    /**
     * @EndPoint(ContentType="application/json")
     */
    public function world($name = null) {

        $name = ($name ===null) ? "Adam" : $name;
        return 'Hello world. I am '.$name;
    }
}
```

# Request headers

Headers can be handled by [injecting](Dependency-injection) request object. To do so type hint your
endpoint variable with interface IHaveHeaders, e.g.

```php
use AtomPie\Web\Boundary\IHaveHeaders;

class Calculator {
    /**
     * @EndPoint(ContentType="application/json")
     */
    public function divide($number1, $number2, IHaveHeaders $requestHeaders) {
        $header = $requestHeaders->getHeader('Accept');
        return $header->getValue();
    }
}
```

To read more about dependency injection such as IHaveHeaders objects
read [dependency injection section](Dependency-injection)

