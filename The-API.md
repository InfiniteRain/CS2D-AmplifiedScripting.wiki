# 2 - The API

This section will go into smallest of the details about the actual usage of this API. Before we start discussing anything else, there is an important thing you have to know beforehand. As all of you might already have guessed, CAS is integrated into basic OOP implementation. The OOP module is very similar to the way OOP in Python is. That means that there isn't a dedicated way to declare a static, private, protected or public fields. Instead, everything is much more basic. If the field of the instance starts with an underscore (_), that means that this field is meant to be private and you shouldn't touch it (even though, nothing restricts you from actually changing it). Due to almost everything in this module being integrated into OOP, whenever you encounter a variable starting with an underscore, it's probably best that you don't touch it. Instead, use setter and getter methods if those are available.

In the first section we will cover the OOP module in a more detailed way.

## 2.1 - OOP Module

This subsection assumes that you have a basic understanding of the OOP. If you don't, [read about it here](https://en.wikipedia.org/wiki/Object-oriented_programming). Now that that's done, let's get right into it.

The OOP module of CAS actually consists of only a single Lua function, called `cas.class`. This function returns a _class_. A class is actually just a table with a few Lua metatable implementations. Upon creation, a class has only one compulsory static method, which is `new`. As obvious as it might sound, the `new` method returns an instance of said class. After the creation of the class, you can declare a constructor and/or a destructor for it. The constructor is an instance method which gets executed whenever the instance was actually instantiated. The arguments passed to the `new` method get passed to the constructor. The destructor is also an instance method, but it runs whenever the instance was garbage-collected.

This OOP module also supports inheritence. The `cas.class` function can actually take a single argument. If you pass another class as an argument to the `cas.class` function, then the newly created class will inherit all the properties of the passed class. All children get an instance field `super`, which is used to access the values of the parent class. The `super` field can actually be called as a method, in that case the constructor of the parent class will be called. It can also be used as a table, in which case it will just act like the parent class.

Well, that pretty much sums it up. But even then, I'll show you a practical example on how to use it. Let's say that we want to create an RPG mod and we are working on the enemies players can fight. What an enemy usually has? Well, first and foremost, it has to be located somewhere on the map, so that means that a monster has to have a position.

    ourBasicClass = cas.class()