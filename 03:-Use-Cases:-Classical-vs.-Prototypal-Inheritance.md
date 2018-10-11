## Classical vs. Prototypal Inheritance Use Cases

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

Each JavaScript object has an internal `prototype` property pointing to another object called its prototype. We can see this in the console when we look at `Array.prototype`. Since a JS object can have only one prototype, the creation of objects inheriting from others creates a chain called the prototype chain.  

```
const mother = {
    foo: function() {
        console.log("bar");
    }
};
const infant = Object.create( mother );
infant.hasOwnProperty("foo"); // false
mother.hasOwnProperty("foo"); // true
infant.foo(); // "bar"
```

`Object.create()` creates a new, empty object that has `mother` in its prototype chain. That means that even though `infant` doesn’t have its own `foo()` method, it has access to the `foo()` method from `mother`.

If we weren't going to use prototypal inheritance, the code above would have a bit more repetition. The more complex the code, the more repetition you may start using in your program. This is where prototypal inheritance helps you out so you will maintain DRY code!


***


```
const mother = {
  hello: function hello() {
    return `Hello, my infant's name is ${ this.name }`;
  }
};

const infant = Object.assign({}, mother, {name: 'Alice'});

const msg = infant.hello();

console.log(msg); // Hello, my infant's name is Alice
```

With this, we can create the names of an entire family as they relate to the mother by using `Object.assign()`!
