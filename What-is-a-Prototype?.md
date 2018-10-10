# Prototypal inheritance

## Our universal definition of *prototype* and *inheritance*:

**_Prototype: A model of something from which other forms are developed or copied._**

**_Inheritance: To derive (a quality, characteristic, or predisposition) genetically from one's parents or ancestors._**

***

Class Inheritance in Ruby: `def Infant < Mother`

* `Infant` class now inherits everything within `Mother` class!
* This is what's considered _classical_ inheritance.

***

Prototypal Inheritance in JavaScript: 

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