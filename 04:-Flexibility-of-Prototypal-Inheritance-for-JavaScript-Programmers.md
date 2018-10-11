## Flexibility of Prototypal Inheritance for JavaScript Programmers

![Prototype Chain](https://github.com/eamoses/prototypal-inheritance/blob/master/prototype-chain.png)

The flexibility JavaScript programmers get out of prototypal inheritance is illustrated in this image. We can use `Object.create()` to create a new prototype and summon all of the properties of the parent object any time we want!

In this case, as opposed to Ruby, we don't have to ever touch the parent object again because we can chain prototypes off of each object we create.  

In Ruby, we don't have the flexibility of chaining. Whichever class we create and we want to inherit from that class, we'll have to create a wholly new class to inherit from the previous.

The closest Ruby will get to JavaScript's `prototype chain` is its object hierarchy, which looks something like this:

```
module Cousin
end

class Parent
    # stuff here
end

class Infant < Parent
    include Cousin
end

p Alpaca.ancestors
# [Infant, Cousin, Parent, Object, Kernel, BasicObject]
```

In this hierarchy, only the `Infant` class uses the `Cousin` module, and also adopts all properties from the `Parent` class. 

The `Object` is the default parent of all classes in Ruby. 

`Kernel` is a module inside the `Object` class (This is where `puts` is defined, for example).  

`BasicObject` is an empty class from which all other classes extend from. It has only a handful of methods, the bare minimum you need to create an instance of an object, such as `new`.