## Classical vs. Prototypal Inheritance

### Class Inheritance in Ruby

***

Class Inheritance in Ruby: `def Infant < Mother`

* `Infant` class now inherits everything within `Mother` class!
* This is what's considered _classical_ inheritance.

***

### Prototypal Inheritance in JavaScript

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

`Object.create()` creates a new, empty object that has `mother` in its prototype chain. That means that even though `infant` doesn’t have its own foo() method, it has access to the foo() method from `mother`.