## Flexibility of Prototypal Inheritance for JavaScript Programmers

![Prototype Chain](https://github.com/eamoses/prototypal-inheritance/blob/master/prototype-chain.png)

The flexibility JavaScript programmers get out of prototypal inheritance is illustrated in this image. We can use `Object.create()` to create a new prototype and summon all of the properties of the parent object any time we want!

In this case, as opposed to Ruby, we don't have to ever touch the parent object again because we can chain prototypes off of each object we create.  In Ruby, we don't have the flexibility of chaining. Whichever class we create and we want to inherit from that class, we'll have to create a wholly new class to inherit from the previous.