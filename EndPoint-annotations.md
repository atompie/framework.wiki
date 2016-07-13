# EndPoint annotations

In order to expose you method to the web it must be annotated. Basic anotations are:

| Annotation | Description|
|------------|------------|
|@Endpoint   | Expose method to the web. Class namespace must be defined in .atompie/boot.php as EndPoint namespace.|
|@Client     | Defines client constrains. For example browser must accept json content.|
|------------|------------|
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

