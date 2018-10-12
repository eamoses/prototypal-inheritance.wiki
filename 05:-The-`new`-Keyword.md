## The `new` Keyword

```
function NEW(constructor, argsArray) { // Define NEW function
    var obj = {}; // Create a new object
    obj.__proto__ = constructor.prototype; // Link the object to its prototype, naming that link __proto__
    constructor.apply(obj, argsArray); // Execute the constructor function, which sets the context (this) to the new object
    return obj; // Return the created object
}
function Parent(name) {
    this.name = name;
}
Parent.prototype.greet = function() {
    console.log("Hi, I'm " + this.name); 
}
var mom = NEW(Parent, ["Mom"]);
var dad = new Parent("Dad");
```

[Constructor Reference on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/constructor)