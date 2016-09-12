# Request parameter validation

Param validation should be divided into two types of validations.
First is type validation, Second is business validation. Lets assume
write application for adults and we take param age. 

Age has some invariant features such as:

 * It should be integer
 * It should be greater then 0
 
This validation can be called type validation or invariants of type Age.

Other validation can be business rule that does not allow people under 18 
to access your page. I assume that this business rule is applied can change.
Sometimes people over 16 can view your page, sometimes they can not. 
What I want to show it that validation can be business rule and not always
is should be executed on the param level.

Let's code validation of invariant rules.

First create value object Age. It takes age and validates it during
object construction. Implement static method __build in order to 
inject object into EndPoint. 

```php
class Age {

    /**
     * @var int
     */
    private $age;
    
    /**
     * @var string
     */
    private $unit;

    public function __construct($age, $unit = 'year') {
        
        // Validation 
        
        if(!is_int($age)) {
            throw new \Exception('Age must be integer.');
        }
        
        if($age<0) {
            throw new \Exception('Age can not be less then 0');
        }
        
        $this->age = $age;
        $this->unit = $unit;
    }
    
    public function getAge() {
        return $this->age;
    }
    /**
     * @return string
     */
    
    public  function getUnit()
    {
        return $this->unit;
    }
    
    public function __toString() {
        return $this->age.' '.$this->unit;
    }
    
    /**
     * Builds age param during injection.
     * @param $age
     * @return Age
     */
    public static function __build($age) {
        return new Age($age);
    }
}
```
Write EndPoint that uses Age value object.

```php
class EndPoint {
    public function checkAge(Age $age) {
        return $age->getAge();
    }
}
```

# How it works

When request reaches you EndPoint checkAge method dependency injection is invoked in order to inject Age object. System checks if EndPoint is configured to use custom injection function or __build factory method [see dependency injection for more details.]. It this case __build factory method is used. Notice that__build method has $age typeless parameter. That means that during invocation parameter age will be injected into this method. AtomPie framework has a tree like dependency injection model. So if object requires another object you can use dependency injection as well. 