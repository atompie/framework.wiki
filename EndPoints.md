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