# EndPoint annotations

In order to expose you method to the web it must be annotated. Basic annotations are:

| Annotation | Description|
|------------|------------|
|@Endpoint   | Expose method to the web. Class namespace must be defined in .atompie/boot.php as EndPoint namespace.|
|@Client     | Defines client constrains. For example if you want to be sure that client (e.g. browser) accepts json content annotate method with @Client.|

# @EndPoint annotation

EndPoint annotation have the following attributes

| Attribute | Description    |
|-----------|----------------|
|ContenType | Defines the content type of EndPoint response. Basically it defines content-type header of  response. |

## @EndPoint annotation example

```php
class Calculator {
    /**
     * @EndPoint(ContentType="application/json")
     */
    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

# @Client annotation

Client annotation defines client (most of the time it is browser) accepted behaviour.
For example you can validate that client sends parameter as POST method or check that the 
request sent by client has data encoded as json.

| Attribute | Description    |
|-----------|----------------|
| Accept    | Checks accept header in request. |
| Method    | Checks method of the request. In order to define more then one method pass values separated by commas. Example "GET,PUT" |
| ContentType | Checks content-type of the content sent to end point. |
| Type      | Checks type of request. Possible types of request are "WebRequest", "Ajax" |

## @Client annotation examples

```
@Client(Accept="application/json", Method="PUT", ContentType="application/json")
```

Above annotation will check if the request sent by client is a PUT request, containing
application/json type of content and will accept response as application/json.

```
@Client(Accept="text/html", Method="GET", Type="WebRequest")
```

Another annotation example will check if client (browser) accepts html and request is
sent as GET web request. There may be 
