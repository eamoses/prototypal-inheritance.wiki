## Classical vs. Prototypal Inheritance

### Class Inheritance in Ruby

As we've learned, Ruby is a class-based language.

***

Class Inheritance in Ruby: 

```
Class Mother
    def someMotherFunctionality
        # Infant will inherit this
    end
end

Class Infant < Mother
end
```

* Creating a class which defines an object
* `Infant` class now inherits everything within `Mother` class!
* This is what's considered _classical_ inheritance.

***

### Prototypal Inheritance in JavaScript

Javascript, on the other hand, is a prototype-based language. This means that behavior reuse, or inheritance, is performed by cloning existing objects that serve as prototypes!

```
var mother = {
    foo: function() {
        console.log("bar");
    }
};
var infant = Object.create( mother );
infant.hasOwnProperty("foo"); // false
parent.hasOwnProperty("foo"); // true
infant.foo(); // "bar"
```

`Object.create()` creates a new, empty object that has `mother` in its prototype chain. That means that even though `infant` doesn’t have its own `foo()` method, it has access to the `foo()` method from `mother`.