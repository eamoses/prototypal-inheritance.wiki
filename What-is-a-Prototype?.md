# Prototypal inheritance

## Our universal definition of *prototype* and *inheritance*:

**_Prototype: A model of something from which other forms are developed or copied._**

**_Inheritance: To derive (a quality, characteristic, or predisposition) genetically from one's parents or ancestors._**

***

Class Inheritance in Ruby: `def Child < Parent`

* `Child` class now inherits everything within `Parent` class!

***

Inheritance in JavaScript: 

```
function Dog(){}
Dog.prototype.bark = function() {
 console.log(‘woof!’);
};
```